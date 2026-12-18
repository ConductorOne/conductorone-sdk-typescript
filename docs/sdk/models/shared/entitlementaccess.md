# EntitlementAccess

An entitlement in an app.

## Example Usage

```typescript
import { EntitlementAccess } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EntitlementAccess = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `app`                                                                       | [shared.ServiceNowApp](../../../sdk/models/shared/servicenowapp.md)         | :heavy_minus_sign:                                                          | N/A                                                                         |
| `displayName`                                                               | *string*                                                                    | :heavy_minus_sign:                                                          | The entitlement's display name.                                             |
| `ref`                                                                       | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md) | :heavy_minus_sign:                                                          | N/A                                                                         |