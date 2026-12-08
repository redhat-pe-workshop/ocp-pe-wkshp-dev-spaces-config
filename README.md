# ocp-pe-wkshp-dev-spaces-config

## Connect OpenCode to Developer Hub

The AI assistant overlay mounts an optional OpenCode profile at
`/globalconfig/opencode-rhdh.json`. In a workspace terminal, set the HTTPS
origin of your Developer Hub route and enter the bearer token issued for MCP
access. Start OpenCode in the same terminal to use the connection alongside
the workspace's model configuration.

```bash
export RHDH_BASE_URL='https://backstage-developer-hub-rhdh.<cluster-ingress-domain>'
read -rs -p 'Developer Hub MCP token: ' RHDH_MCP_TOKEN && echo
export RHDH_MCP_TOKEN
export OPENCODE_CONFIG=/globalconfig/opencode-rhdh.json
opencode mcp list
opencode
```

The `developer-hub` entry should show as connected. The portal must be
running with the MCP Actions backend enabled for the handshake to succeed.
