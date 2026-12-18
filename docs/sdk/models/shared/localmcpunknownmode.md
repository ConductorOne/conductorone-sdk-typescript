# LocalMcpUnknownMode

Behavior for local agent harnesses calling unregistered MCP servers. Unspecified observes calls.

## Example Usage

```typescript
import { LocalMcpUnknownMode } from "conductorone-sdk-typescript/sdk/models/shared";

let value: LocalMcpUnknownMode = "LOCAL_MCP_UNKNOWN_MODE_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"LOCAL_MCP_UNKNOWN_MODE_UNSPECIFIED" | "LOCAL_MCP_UNKNOWN_MODE_OBSERVE" | "LOCAL_MCP_UNKNOWN_MODE_BLOCKED" | Unrecognized<string>
```