# RequestPendingApproval

A request waiting for approval.

## Example Usage

```typescript
import { RequestPendingApproval } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestPendingApproval = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `waitingOn`                                                                  | [shared.Person](../../../sdk/models/shared/person.md)[]                      | :heavy_minus_sign:                                                           | Up to 3 people who must act now.                                             |
| `waitingOnMore`                                                              | *boolean*                                                                    | :heavy_minus_sign:                                                           | True when more people than listed in waiting_on must act. Show "and others". |