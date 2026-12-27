# Error Catalog — urirun-connector-mcp

Consumer error catalog required by `wellmanifest/logs`, derived from `urirun_api_mcp/server.py`.

## JSON-RPC 2.0 Error Responses

| Code | Message | Source | Summary |
| --- | --- | --- | --- |
| `-32601` | `unknown method: <method>` | `urirun_api_mcp/server.py` | Requested JSON-RPC method is not supported. |
| `-32602` | `unknown tool` | `urirun_api_mcp/server.py` | `tools/call` referenced a tool not present in the runtime registry. |
| `isError=true` | tool envelope error | `urirun_api_mcp/server.py` | Set on `tools/call` responses when the upstream runtime envelope has `ok=false`. |
