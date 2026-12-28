---
title: Building a Host
group: Getting Started
description: Embed MCP App Views with AppBridge — handshake, display modes, entrypoints, view state, and what basic-host does that a production host still has to decide.
---

# Building a Host

A host is the chat client that connects to MCP servers, renders a View in a sandboxed iframe, and proxies JSON-RPC between that iframe and the server. The SDK class for the iframe channel is {@link app-bridge!AppBridge `AppBridge`}. It is a separate connection from the MCP `Client` in `@modelcontextprotocol/client` that talks to the server.

[`examples/basic-host`](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host) is a reference you can run. It is not a supported product, and several of its choices (where state is stored, which CSP sources it allows, how it frames the iframe) are stricter or looser than the specification's minimum. Copy the protocol handling. Decide the product behavior yourself.

## Lifecycle

1. Connect an MCP `Client` to the server and list its tools.
2. For a tool whose UI you will show, read the `ui://` resource and render its HTML in a sandboxed iframe.
3. Construct `AppBridge` with the host capabilities and the initial host context. Register every `on*` handler, then `connect()` with a {@link message-transport!PostMessageTransport `PostMessageTransport`} aimed at the iframe.
4. The View sends `ui/initialize`. The bridge answers with your capabilities and context. Wait for `ui/notifications/initialized` before sending tool data.
5. Call `sendToolInput` once, then `sendToolResult` when the tool call finishes. `sendToolInput` is required before `sendToolResult`.
6. Call `teardownResource` before removing the iframe, and wait for the View to acknowledge it.

<!-- prettier-ignore -->
```ts source="../src/app-bridge.examples.ts#AppBridge_basicUsage"
// Create MCP client for the server
const client = new Client({
  name: "MyHost",
  version: "1.0.0",
});
await client.connect(serverTransport);

// Create bridge for the View
const bridge = new AppBridge(
  client,
  { name: "MyHost", version: "1.0.0" },
  { openLinks: {}, serverTools: {}, logging: {} },
);

// Set up iframe and connect
const iframe = document.getElementById("app") as HTMLIFrameElement;
const transport = new PostMessageTransport(
  iframe.contentWindow!,
  iframe.contentWindow!,
);

bridge.oninitialized = () => {
  console.log("View initialized");
  // Now safe to send tool input
  bridge.sendToolInput({ arguments: { location: "NYC" } });
};

await bridge.connect(transport);
```

`sendToolResult` is valid only after `initialized`. Register handlers before `connect()`: the View can send requests as soon as the handshake completes.

Requests that are not `ui/initialize` or `ping`, and that arrive before `initialized`, are still dispatched. The bridge logs a warning. Treat that as a View bug, not as a cue to answer early.

## Finding the UI

{@link app-bridge!getToolUiResourceUri `getToolUiResourceUri`} reads `_meta.ui.resourceUri` (and the deprecated flat `_meta["ui/resourceUri"]`). It throws when a URI is present but does not start with `ui://`.

Fetch that resource. Prefer `_meta` on the `resources/read` content item; fall back to `_meta` on the `resources/list` entry. That object carries CSP, permissions, and (in the draft) display modes. The HTML itself is `text`, or base64 in `blob`. Its MIME type is `text/html;profile=mcp-app`.

The stable specification recommends a double iframe (an outer sandbox proxy and an inner frame that holds the HTML). The [draft](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx) no longer requires one architecture: any framing that keeps the View off the host origin and limits it to `postMessage` is allowed. `basic-host` still uses the double iframe. See its [README](https://github.com/modelcontextprotocol/ext-apps/tree/main/examples/basic-host).

## CSP

Build the iframe's Content Security Policy from `_meta.ui.csp`. `connectDomains` maps to `connect-src`. `resourceDomains` maps to `img-src`, `script-src`, `style-src`, `font-src`, and `media-src`. `frameDomains` maps to `frame-src`.

If `ui.csp` is omitted, the stable specification requires a restrictive default. Images and media may use `data:`. `connect-src` is `'none'`. `blob:` is not in that default, so `URL.createObjectURL()` media stays blocked unless the server lists `"blob:"` in `resourceDomains` or you allow the scheme yourself. `basic-host` allows `blob:` for images, media, fonts, scripts, and workers even when the server does not ask for it (`examples/basic-host/serve.ts`). A View that plays there can still fail in a host that follows the default. See [CSP & CORS](./csp-cors.md).

## Display modes

Read the modes from the resource, not from the deprecated `appCapabilities.availableDisplayModes`. {@link app-bridge!getViewDisplayModes `getViewDisplayModes`} returns the resource list when it is an array, with values this SDK does not know left out, and otherwise returns the capability list unchanged. A non-array on the resource counts as "not set", so the capability list is used.

{@link app-bridge!getPreferredDisplayMode `getPreferredDisplayMode`} returns `preferredDisplayMode` only when the host offers it and, if the resource lists modes, the preference is one of them. Apply it as the initial `hostContext.displayMode`, before the View is first shown. Do not apply it again when you restore a View the user had already left: `basic-host` skips the preference for a reloaded tool call so a user who exited fullscreen is not put back into it.

<!-- prettier-ignore -->
```ts source="../src/app-bridge.examples.ts#getPreferredDisplayMode_initialContext"
const availableDisplayModes: McpUiDisplayMode[] = ["inline", "fullscreen"];
const displayMode =
  getPreferredDisplayMode(resourceUiMeta, availableDisplayModes) ?? "inline";

const bridge = new AppBridge(
  mcpClient,
  { name: "MyHost", version: "1.0.0" },
  { openLinks: {} },
  { hostContext: { displayMode, availableDisplayModes } },
);
```

Grant a later `ui/request-display-mode` only when both you and the View support it. Return the mode you actually applied.

<!-- prettier-ignore -->
```ts source="../src/app-bridge.examples.ts#getViewDisplayModes_grantRequest"
bridge.onrequestdisplaymode = async ({ mode }) => {
  const viewModes = getViewDisplayModes(
    resourceUiMeta,
    bridge.getAppCapabilities(),
  );
  if (hostModes.includes(mode) && (viewModes?.includes(mode) ?? true)) {
    currentDisplayMode = mode;
  }
  return { mode: currentDisplayMode };
};
```

Tell the View about the new mode with `setHostContext` or `sendHostContextChange`. `basic-host` also watches the iframe with a `ResizeObserver` and sends `containerDimensions` when the width changes, which covers the layout shift after a mode change.

## Entrypoints

`_meta.ui.entrypoints` (draft) marks a tool the user can open from your UI. {@link app-bridge!getToolEntrypoints `getToolEntrypoints`} returns the well-formed entries and skips malformed ones. It returns `[]` when the tool has no valid UI resource. Ignore types you do not support. `"file"` is reserved and not defined.

| `type`     | Offer it...                                 | Call the tool with |
| ---------- | ------------------------------------------- | ------------------ |
| `"global"` | as a starting point, such as a list of apps | `{}`               |
| `"thread"` | inside an existing conversation             | `{}`               |

<!-- prettier-ignore -->
```ts source="../src/app-bridge.examples.ts#getToolEntrypoints_listGlobal"
const { tools } = await client.listTools();

// Offer these in the host's own UI, e.g. in a list of apps
const launchable = tools.filter((tool) =>
  getToolEntrypoints(tool).some((entrypoint) => entrypoint.type === "global"),
);

// When the user picks one, open it with no arguments
// and render its view as for any other tool call
const result = await client.callTool({
  name: launchable[0].name,
  arguments: {},
});
```

Constraints from the draft, which `basic-host` follows:

- Call the tool only because the user activated your UI. Reloading the page is not that action: show a result you already kept, or call again only when the user asks.
- Leave out a tool whose input schema has required properties. Both types are opened with `{}`.
- `visibility` does not apply to the call you make. A tool with `visibility: ["app"]` can still be opened by the user. If the only way you can open an entrypoint is to ask the agent, leave out tools the model cannot see.
- A `"thread"` entry belongs to the conversation it was opened in. Its `ui/message` and `ui/update-model-context` requests reach that conversation. Each conversation gets its own View.
- For a `"global"` entry, you choose whether to start a conversation and which conversation those requests reach. The View cannot assume either choice.

`basic-host` lists `"global"` under **Apps** and `"thread"` under **In this conversation** (`examples/basic-host/src/entrypoints.tsx`). It has one conversation, the page, so both open in the same place.

## View state

`ui/set-view-state` (draft) lets the View ask you to keep a JSON object for one View instance: the View you render for one tool call. You show it to neither the model nor the server. A new call of the same tool starts with nothing saved.

Advertise the capability only together with the state you will hand back:

- Read whatever you stored for this View instance before you construct the bridge.
- Pass `viewState: { maxBytes }` in host capabilities and `viewState` (the object, or `null` when nothing is saved) in the initial `hostContext`.
- If the read fails, pass neither. The bridge omits the capability when `hostContext.viewState` is omitted, so the View will not overwrite state it has not seen.

`maxBytes` is the length of the state as UTF-8 JSON with no whitespace, in the form `JSON.stringify` produces (RFC 8785 §3.2.2). The bridge refuses a larger save, a value that is not JSON (`BigInt`, a cycle), and any save when the capability is missing or `readOnly`. Set `readOnly: true` when a recipient may see the state but must not change it, such as a shared conversation.

<!-- prettier-ignore -->
```ts source="../src/app-bridge.examples.ts#AppBridge_onsetviewstate_store"
bridge.onsetviewstate = async ({ state }) => {
  // The host derives the key (user, server, View instance), never the View.
  // An error from put() reaches the View as -32603: try again later
  await savedStateStore.put(viewInstanceKey, state);
  return {};
};
```

Throw a `ProtocolError` with `ProtocolErrorCode.InvalidParams` (`-32602`) when this state cannot be stored as given. Any other throw reaches the View as `-32603` with no message from your storage layer, so a key name in the error text stays on the host. Return only after the write has landed: the handler runs one save at a time, later saves wait, and a `ui/initialize` that arrives during a write waits too. Saves that pile up during a write are coalesced to the newest. `setHostContext` does not echo `viewState` back to the View.

`basic-host` keeps tool calls and view state in `localStorage` (`examples/basic-host/src/storage.ts`), advertises `maxBytes: 65536`, and deletes both when the call is closed. A production host would keep them with the conversation.

## Requests the View will make

Handle the methods you advertised. Common ones:

| Handler                             | Request                            | What the host does                                       |
| ----------------------------------- | ---------------------------------- | -------------------------------------------------------- |
| `oncalltool`                        | `tools/call`                       | Forward to the server, or run a tool the View registered |
| `onlistresources`, `onreadresource` | `resources/list`, `resources/read` | Forward to the server                                    |
| `onmessage`                         | `ui/message`                       | Add the message to the conversation                      |
| `onupdatemodelcontext`              | `ui/update-model-context`          | Keep the snapshot for the next model turn                |
| `onopenlink`                        | `ui/open-link`                     | Open the URL, after your own checks                      |
| `onsizechange`                      | `ui/notifications/size-changed`    | Resize the iframe                                        |
| `onloggingmessage`                  | `notifications/message`            | Log it. `basic-host` prints these with a `[HOST]` prefix |
| `onsetviewstate`                    | `ui/set-view-state`                | Store the JSON for this View instance                    |

Forwarded server calls should use the same user and consent rules as a call the agent made. The View can also register tools with `App.registerTool`. Those show up on the iframe channel's `tools/list`. By default the SDK mirrors them into `document.modelContext` when the page provides WebMCP, and serves the page's own WebMCP tools back over that channel.

## Teardown

Call `teardownResource` and wait for the result before dropping the iframe. The View uses that turn to flush a debounced save. `basic-host` does this when a call is closed.
