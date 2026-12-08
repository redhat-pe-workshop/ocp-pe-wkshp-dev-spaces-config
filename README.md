# ocp-pe-wkshp-dev-spaces-config

## Use Developer Hub from OpenCode

Start `opencode` in a workshop Dev Spaces terminal. The default research
agent can look up catalog entities and read TechDocs. Run `opencode mcp list`
to check the connection. The `developer-hub` server should show as connected
once the Developer Hub MCP Actions backend is running.

The [workshop GitOps chart](https://github.com/rhpds/platform-engineering-workshop/pull/13)
supplies the cluster-specific Developer Hub route in the default OpenCode
configuration and injects the workshop MCP token from Vault at workspace
startup. After GitOps syncs, stop and start an existing workspace to pick up
the new configuration.
