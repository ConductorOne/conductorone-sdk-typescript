# RequestActions

What the caller can do with a request now.

This message contains a oneof named withdraw. Only a single field of the following list may be set at a time:
  - allowed
  - blocked


## Example Usage

```typescript
import { RequestActions } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestActions = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `allowed`                                                               | [shared.WithdrawAllowed](../../../sdk/models/shared/withdrawallowed.md) | :heavy_minus_sign:                                                      | N/A                                                                     |
| `blocked`                                                               | [shared.WithdrawBlocked](../../../sdk/models/shared/withdrawblocked.md) | :heavy_minus_sign:                                                      | N/A                                                                     |
| `canComment`                                                            | *boolean*                                                               | :heavy_minus_sign:                                                      | True when the caller may comment.                                       |