# CustomRoleServiceListApprovalsResponse

CustomRoleServiceListApprovalsResponse returns one page of approvals.

## Example Usage

```typescript
import { CustomRoleServiceListApprovalsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceListApprovalsResponse = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `list`                                                                          | [shared.CustomRoleApproval](../../../sdk/models/shared/customroleapproval.md)[] | :heavy_minus_sign:                                                              | The approvals on this page, newest first.                                       |
| `nextPageToken`                                                                 | *string*                                                                        | :heavy_minus_sign:                                                              | The token for the next page, empty on the last page.                            |