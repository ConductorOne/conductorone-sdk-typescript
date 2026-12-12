# C1ApiCustomRoleV1CustomRoleServiceListVersionsRequest

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceListVersionsRequest } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceListVersionsRequest = {
  customRoleId: "<id>",
};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `customRoleId`                                            | *string*                                                  | :heavy_check_mark:                                        | N/A                                                       |
| `pageSize`                                                | *number*                                                  | :heavy_minus_sign:                                        | N/A                                                       |
| `pageToken`                                               | *string*                                                  | :heavy_minus_sign:                                        | N/A                                                       |
| `view`                                                    | [operations.View](../../../sdk/models/operations/view.md) | :heavy_minus_sign:                                        | How much of each version to return. Defaults to basic.    |