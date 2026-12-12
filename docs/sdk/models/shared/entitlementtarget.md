# EntitlementTarget

An entitlement to request.

## Example Usage

```typescript
import { EntitlementTarget } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EntitlementTarget = {};
```

## Fields

| Field                                                                                                                                                                                | Type                                                                                                                                                                                 | Required                                                                                                                                                                             | Description                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `accountId`                                                                                                                                                                          | *string*                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                   | The account to grant access to. Empty lets ConductorOne choose the person's only account; when the person has several accounts the request is rejected with reason account required. |
| `ref`                                                                                                                                                                                | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md)                                                                                                          | :heavy_minus_sign:                                                                                                                                                                   | N/A                                                                                                                                                                                  |