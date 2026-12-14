# Installing the Limrun MCP server

Limrun's MCP server is hosted at `https://mcp.limrun.com/mcp` and uses the streamable HTTP
transport. There is nothing to clone, build or run locally.

## Before you start

The user needs a Limrun account, from https://limrun.com. Ask the user for a Limrun API key.
They create one in the Limrun console under **Settings**, **API Keys**. Keys start with `lim_`.

## Add the server

Add this entry to `cline_mcp_settings.json`, replacing `<LIM_API_KEY>` with the user's key:

```json
{
  "mcpServers": {
    "limrun": {
      "type": "streamableHttp",
      "url": "https://mcp.limrun.com/mcp",
      "headers": {
        "Authorization": "Bearer <LIM_API_KEY>"
      }
    }
  }
}
```

The server also supports OAuth sign-in. In a client that handles MCP OAuth, leave out
`headers` and approve access in the browser window that opens on first use.

## Check the connection

A 401 error when Cline connects means the API key is missing or wrong. Once connected, call
the `list-instances` tool. It returns the organization's running devices, or an empty list.

To try a device, call `create-ios-simulator`, `create-android-emulator` or
`create-macos-instance`, then `ios-screenshot-and-element-tree`,
`android-screenshot-and-element-tree` or `macos-screenshot` with the returned `instanceId`.
Call `stream-device` to show the user the live screen of an iOS simulator or Android emulator.
Call `delete-instance` when done.

## Tools

- Devices: `create-ios-simulator`, `create-android-emulator`, `create-macos-instance`,
  `list-instances`, `get-instance-status`, `delete-instance`, `stream-device`.
- iOS: `ios-screenshot-and-element-tree`, `ios-use`, `ios-app`, `ios-open-url`, `ios-logs`.
- Android: `android-screenshot-and-element-tree`, `android-use`, `android-open-url`.
- macOS: `macos-screenshot`, `macos-element-tree`, `macos-use`, `macos-run`, `macos-app`,
  `macos-open-url`, `macos-logs`.
- Apps and skills: `list-apps`, `get-agent-skill`.
- Support: `submit-support-request`, `submit-feedback`.

Builds and local files are not on this server. Call `get-agent-skill` for the `lim` CLI steps.
See https://docs.limrun.com/agents/remote-mcp for each tool.
