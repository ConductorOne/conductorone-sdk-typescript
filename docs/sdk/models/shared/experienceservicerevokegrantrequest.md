# ExperienceServiceRevokeGrantRequest

The ExperienceServiceRevokeGrantRequest message requests revocation of the caller's own access.

## Example Usage

```typescript
import { ExperienceServiceRevokeGrantRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceRevokeGrantRequest = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `grant`                                                                                           | [shared.AppEntitlementUserBindingRef](../../../sdk/models/shared/appentitlementuserbindingref.md) | :heavy_minus_sign:                                                                                | N/A                                                                                               |
| `justification`                                                                                   | *string*                                                                                          | :heavy_minus_sign:                                                                                | Why the access is no longer needed.                                                               |