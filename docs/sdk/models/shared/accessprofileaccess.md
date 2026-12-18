# AccessProfileAccess

An access profile.

## Example Usage

```typescript
import { AccessProfileAccess } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AccessProfileAccess = {};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `displayName`                                                                         | *string*                                                                              | :heavy_minus_sign:                                                                    | The access profile's display name.                                                    |
| `entitlementCount`                                                                    | *number*                                                                              | :heavy_minus_sign:                                                                    | The number of entitlements the profile includes. Absent when the number is not known. |
| `ref`                                                                                 | [shared.RequestCatalogRef](../../../sdk/models/shared/requestcatalogref.md)           | :heavy_minus_sign:                                                                    | N/A                                                                                   |