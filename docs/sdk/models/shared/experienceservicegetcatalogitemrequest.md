# ExperienceServiceGetCatalogItemRequest

The ExperienceServiceGetCatalogItemRequest message gets an item, whether the person already has or has requested it, and the configuration used to request it.

This message contains a oneof named item. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile


## Example Usage

```typescript
import { ExperienceServiceGetCatalogItemRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetCatalogItemRequest = {};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `accessProfile`                                                                                                                  | [shared.RequestCatalogRef](../../../sdk/models/shared/requestcatalogref.md)                                                      | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |
| `entitlement`                                                                                                                    | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md)                                                      | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |
| `requestedForUserId`                                                                                                             | *string*                                                                                                                         | :heavy_minus_sign:                                                                                                               | The person access is requested for. Defaults to the caller. ConductorOne checks whether the caller may request for other people. |
| `scopeRole`                                                                                                                      | [shared.ScopeRoleRef](../../../sdk/models/shared/scoperoleref.md)                                                                | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |