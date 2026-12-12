# CustomRoleServiceListVersionsResponse

CustomRoleServiceListVersionsResponse returns one page of versions.

## Example Usage

```typescript
import { CustomRoleServiceListVersionsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceListVersionsResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `list`                                                                        | [shared.CustomRoleVersion](../../../sdk/models/shared/customroleversion.md)[] | :heavy_minus_sign:                                                            | The versions on this page, newest first.                                      |
| `nextPageToken`                                                               | *string*                                                                      | :heavy_minus_sign:                                                            | The token for the next page, empty on the last page.                          |