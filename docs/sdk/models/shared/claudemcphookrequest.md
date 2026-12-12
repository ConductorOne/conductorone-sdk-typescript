# ClaudeMCPHookRequest

ClaudeMCPHookRequest is the policy-relevant projection of Claude Code hook JSON.
 The HTTP endpoint accepts the complete hook envelope but discards raw inputs and results.

## Example Usage

```typescript
import { ClaudeMCPHookRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ClaudeMCPHookRequest = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `durationMs`                                                                    | *string*                                                                        | :heavy_minus_sign:                                                              | Optional result duration in milliseconds.                                       |
| `hookEventName`                                                                 | *string*                                                                        | :heavy_minus_sign:                                                              | Claude Code hook event name. Only PreToolUse and PostToolUse are supported.     |
| `inputSizeBytes`                                                                | *number*                                                                        | :heavy_minus_sign:                                                              | Size of the input JSON when supplied. Unavailable sizes are zero.               |
| `mcpServer`                                                                     | [shared.ClaudeMCPHookServer](../../../sdk/models/shared/claudemcphookserver.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `responseSizeBytes`                                                             | *number*                                                                        | :heavy_minus_sign:                                                              | Size of the result JSON when supplied. Unavailable sizes are zero.              |
| `sessionId`                                                                     | *string*                                                                        | :heavy_minus_sign:                                                              | Claude Code session identifier used for correlation, not authentication.        |
| `toolName`                                                                      | *string*                                                                        | :heavy_minus_sign:                                                              | Claude Code tool name, including the mcp__server__ prefix.                      |
| `toolUseId`                                                                     | *string*                                                                        | :heavy_minus_sign:                                                              | Claude Code tool-use identifier used for correlation, not authentication.       |