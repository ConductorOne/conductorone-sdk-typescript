# C1ApiCustomRoleV1CustomRoleServiceListRequest

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceListRequest } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceListRequest = {};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `pageSize`                                                                                            | *number*                                                                                              | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |
| `pageToken`                                                                                           | *string*                                                                                              | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |
| `pointer`                                                                                             | [operations.Pointer](../../../sdk/models/operations/pointer.md)                                       | :heavy_minus_sign:                                                                                    | The version each result carries. Custom roles without it are omitted. Defaults to the latest version. |
| `query`                                                                                               | *string*                                                                                              | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |
| `state`                                                                                               | [operations.State](../../../sdk/models/operations/state.md)                                           | :heavy_minus_sign:                                                                                    | Only custom roles whose selected version is in this state.                                            |