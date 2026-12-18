# AIGovernanceSettingsLocalMcpDirectMode

Default for local agent harnesses calling registered MCP sources. Unspecified requires the C1 gateway.

## Example Usage

```typescript
import { AIGovernanceSettingsLocalMcpDirectMode } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AIGovernanceSettingsLocalMcpDirectMode =
  "LOCAL_MCP_DIRECT_MODE_BLOCKED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"LOCAL_MCP_DIRECT_MODE_UNSPECIFIED" | "LOCAL_MCP_DIRECT_MODE_GATEWAY_REQUIRED" | "LOCAL_MCP_DIRECT_MODE_DIRECT_WITH_HOOKS" | "LOCAL_MCP_DIRECT_MODE_BLOCKED" | Unrecognized<string>
```