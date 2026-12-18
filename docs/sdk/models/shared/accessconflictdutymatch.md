# AccessConflictDutyMatch

AccessConflictDutyMatch is a duty in a conflict monitor's list that an
 entitlement is mapped to.

## Example Usage

```typescript
import { AccessConflictDutyMatch } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AccessConflictDutyMatch = {};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `appId`                                                                           | *string*                                                                          | :heavy_minus_sign:                                                                | The app that limits the duty in the list. Empty means entitlements of<br/> every app. |
| `dutyId`                                                                          | *string*                                                                          | :heavy_minus_sign:                                                                | The identifier of the duty.                                                       |
| `precision`                                                                       | [shared.Precision](../../../sdk/models/shared/precision.md)                       | :heavy_minus_sign:                                                                | How tightly the entitlement is tied to the duty.                                  |