# ExperienceServiceListCatalogItemContentsRequest

The ExperienceServiceListCatalogItemContentsRequest message lists the access an access profile includes.

This message contains a oneof named item. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile


## Example Usage

```typescript
import { ExperienceServiceListCatalogItemContentsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceListCatalogItemContentsRequest = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `accessProfile`                                                             | [shared.RequestCatalogRef](../../../sdk/models/shared/requestcatalogref.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `entitlement`                                                               | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `pageSize`                                                                  | *number*                                                                    | :heavy_minus_sign:                                                          | The page size, from 0 to 50. 0 returns the default page size.               |
| `pageToken`                                                                 | *string*                                                                    | :heavy_minus_sign:                                                          | The page token from a previous response.                                    |
| `scopeRole`                                                                 | [shared.ScopeRoleRef](../../../sdk/models/shared/scoperoleref.md)           | :heavy_minus_sign:                                                          | N/A                                                                         |