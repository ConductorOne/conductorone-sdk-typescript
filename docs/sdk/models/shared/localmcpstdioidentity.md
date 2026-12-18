# LocalMCPStdioIdentity

LocalMCPStdioIdentity describes a configured invocation without env or credential values.

## Example Usage

```typescript
import { LocalMCPStdioIdentity } from "conductorone-sdk-typescript/sdk/models/shared";

let value: LocalMCPStdioIdentity = {};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `args`                                                                                             | *string*[]                                                                                         | :heavy_minus_sign:                                                                                 | Ordered, sanitized invocation tokens. Replace values unrelated to server identity with [redacted]. |
| `command`                                                                                          | *string*                                                                                           | :heavy_minus_sign:                                                                                 | The executable basename, without a path.                                                           |