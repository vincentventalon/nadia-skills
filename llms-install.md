# Installing the UseNadia MCP server in Cline

UseNadia (Nadia) is a hosted, remote MCP server. There is nothing to clone, build, download or run
on the user's machine, and no API key to ask for.

- Server name: `nadia`
- Server URL: `https://app.usenadia.com/api/mcp-oauth`
- Transport: Streamable HTTP
- Authentication: OAuth. The user signs in with their own Nadia account in the browser. Do not ask
  the user for a key or a password, and do not add an `Authorization` header.

## Add the server

Add this entry under `mcpServers` in Cline's MCP settings file (`cline_mcp_settings.json`, opened
from the MCP Servers icon, **Configure**, **Configure MCP Servers**; for the Cline CLI,
`~/.cline/data/settings/cline_mcp_settings.json`), keeping the servers already there:

```json
{
  "mcpServers": {
    "nadia": {
      "type": "streamableHttp",
      "url": "https://app.usenadia.com/api/mcp-oauth"
    }
  }
}
```

The same server can be added from the **Remote Servers** tab (Server Name `nadia`, the Server URL
above, Transport Type **Streamable HTTP**), or with the Cline CLI:

```sh
cline mcp add nadia https://app.usenadia.com/api/mcp-oauth --transport http
```

## Sign in

When Cline first connects, the server answers that it needs authorization and Cline opens the
Nadia sign-in page in the browser. The user signs in and approves the access themselves. With the
Cline CLI, `cline mcp` and then **Authorize OAuth** runs the sign-in again.

The user needs a Nadia account (https://usenadia.com/pricing) with their social accounts connected
in the app. Setup guide: https://usenadia.com/docs/mcp/setup

## What the tools can do

The tools act on the user's real social accounts: they publish, schedule, edit and delete posts,
send DMs on Instagram and Messenger, post, reply to, hide and delete comments, reply to Google
reviews, set comment-to-DM automations that then send DMs on their own, register and delete
outgoing webhooks, upload media, and create or delete workspaces. No tool pays or changes the plan,
and none invites or removes a member or changes a role. Deletions wait for the user's yes by
default. Tool reference: https://usenadia.com/docs/mcp/tools
