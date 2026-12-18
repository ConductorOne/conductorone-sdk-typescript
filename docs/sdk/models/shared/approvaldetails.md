# ApprovalDetails

The request details shown with an approval.

## Example Usage

```typescript
import { ApprovalDetails } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalDetails = {};
```

## Fields

| Field                                                                                                                      | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `access`                                                                                                                   | [shared.Access](../../../sdk/models/shared/access.md)                                                                      | :heavy_minus_sign:                                                                                                         | N/A                                                                                                                        |
| `requestNumericId`                                                                                                         | *number*                                                                                                                   | :heavy_minus_sign:                                                                                                         | The task number shown in C1, such as the number in the task's page. Use it to match the approval to its counterpart in C1. |
| `requestedBy`                                                                                                              | [shared.Person](../../../sdk/models/shared/person.md)                                                                      | :heavy_minus_sign:                                                                                                         | N/A                                                                                                                        |
| `requestedFor`                                                                                                             | [shared.Person](../../../sdk/models/shared/person.md)                                                                      | :heavy_minus_sign:                                                                                                         | N/A                                                                                                                        |