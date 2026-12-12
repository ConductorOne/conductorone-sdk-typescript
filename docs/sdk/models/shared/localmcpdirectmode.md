# LocalMcpDirectMode

Override for direct calls from local agent harnesses. Unspecified inherits the tenant setting.

## Example Usage

```typescript
import { LocalMcpDirectMode } from "conductorone-sdk-typescript/sdk/models/shared";

let value: LocalMcpDirectMode = "LOCAL_MCP_DIRECT_MODE_BLOCKED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"LOCAL_MCP_DIRECT_MODE_UNSPECIFIED" | "LOCAL_MCP_DIRECT_MODE_GATEWAY_REQUIRED" | "LOCAL_MCP_DIRECT_MODE_DIRECT_WITH_HOOKS" | "LOCAL_MCP_DIRECT_MODE_BLOCKED" | Unrecognized<string>
```