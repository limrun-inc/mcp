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

To try a device, call `create-ios-simulator` or `create-android-emulator`, then
`ios-screenshot-and-element-tree` or `android-screenshot-and-element-tree` with the returned
`instanceId`. Call `delete-instance` when done.
