# ClaudeMCPHookResponse

ClaudeMCPHookResponse follows Claude Code's native JSON response format.

This message contains a oneof named output. Only a single field of the following list may be set at a time:
  - hookSpecificOutput


## Example Usage

```typescript
import { ClaudeMCPHookResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ClaudeMCPHookResponse = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `hookSpecificOutput`                                                            | [shared.ClaudeMCPHookOutput](../../../sdk/models/shared/claudemcphookoutput.md) | :heavy_minus_sign:                                                              | N/A                                                                             |