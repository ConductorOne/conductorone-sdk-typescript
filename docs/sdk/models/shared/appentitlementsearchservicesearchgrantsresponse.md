# AppEntitlementSearchServiceSearchGrantsResponse

The AppEntitlementSearchServiceSearchGrantsResponse message.

## Example Usage

```typescript
import { AppEntitlementSearchServiceSearchGrantsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AppEntitlementSearchServiceSearchGrantsResponse = {};
```

## Fields

| Field                                                                                                                                                     | Type                                                                                                                                                      | Required                                                                                                                                                  | Description                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `expanded`                                                                                                                                                | [shared.AppEntitlementSearchServiceSearchGrantsResponseExpanded](../../../sdk/models/shared/appentitlementsearchservicesearchgrantsresponseexpanded.md)[] | :heavy_minus_sign:                                                                                                                                        | The objects requested by expand_mask, shared by every item in list. Empty when expand_mask is not set.                                                    |
| `list`                                                                                                                                                    | [shared.AppEntitlementWithUserBinding](../../../sdk/models/shared/appentitlementwithuserbinding.md)[]                                                     | :heavy_minus_sign:                                                                                                                                        | The grants. Each entitlement's app_path, app_resource_type_path, and app_resource_path point into the top-level expanded array.                           |
| `nextPageToken`                                                                                                                                           | *string*                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                        | The nextPageToken field.                                                                                                                                  |