# GroupOwnerChange

Owners added to and removed from a group in one change.

## Example Usage

```typescript
import { GroupOwnerChange } from "conductorone-sdk-typescript/sdk/models/shared";

let value: GroupOwnerChange = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `addEntitlements`                                                             | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md)[] | :heavy_minus_sign:                                                            | The entitlements added as owners.                                             |
| `addUserIds`                                                                  | *string*[]                                                                    | :heavy_minus_sign:                                                            | The IDs of the users added as owners.                                         |
| `removeEntitlements`                                                          | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md)[] | :heavy_minus_sign:                                                            | The entitlements removed as owners.                                           |
| `removeUserIds`                                                               | *string*[]                                                                    | :heavy_minus_sign:                                                            | The IDs of the users removed as owners.                                       |