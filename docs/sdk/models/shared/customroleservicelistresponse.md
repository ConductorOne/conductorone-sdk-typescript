# CustomRoleServiceListResponse

CustomRoleServiceListResponse returns one page of custom roles.

## Example Usage

```typescript
import { CustomRoleServiceListResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceListResponse = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `list`                                                                  | [shared.CustomRoleView](../../../sdk/models/shared/customroleview.md)[] | :heavy_minus_sign:                                                      | The custom roles on this page.                                          |
| `nextPageToken`                                                         | *string*                                                                | :heavy_minus_sign:                                                      | The token for the next page, empty on the last page.                    |