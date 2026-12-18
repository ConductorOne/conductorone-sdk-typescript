# ClaudeMCPHookOutput

ClaudeMCPHookOutput is returned only when a pre-tool check denies the call.

## Example Usage

```typescript
import { ClaudeMCPHookOutput } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ClaudeMCPHookOutput = {};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `hookEventName`                                            | *string*                                                   | :heavy_minus_sign:                                         | Claude Code hook event name, PreToolUse.                   |
| `permissionDecision`                                       | *string*                                                   | :heavy_minus_sign:                                         | Claude Code permission decision, deny.                     |
| `permissionDecisionReason`                                 | *string*                                                   | :heavy_minus_sign:                                         | Safe reason for the denial, with a C1 link when available. |