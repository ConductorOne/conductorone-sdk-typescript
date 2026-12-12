# UserEffectivePolicies

UserEffectivePolicies summarizes the effective sign-in, credential inventory, and recovery policies for a user.

## Example Usage

```typescript
import { UserEffectivePolicies } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserEffectivePolicies = {};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `inventoryPolicy`                                                                                               | [shared.UserEffectiveInventoryPolicySummary](../../../sdk/models/shared/usereffectiveinventorypolicysummary.md) | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `recoveryPolicy`                                                                                                | [shared.UserEffectiveRecoveryPolicySummary](../../../sdk/models/shared/usereffectiverecoverypolicysummary.md)   | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `selfEnrollmentWindowClosesAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                   | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |
| `selfEnrollmentWindowOpen`                                                                                      | *boolean*                                                                                                       | :heavy_minus_sign:                                                                                              | Whether the user's self-enrollment window for adding missing sign-in factors is currently open. Read-only.      |
| `signInPolicy`                                                                                                  | [shared.UserEffectiveSignInPolicySummary](../../../sdk/models/shared/usereffectivesigninpolicysummary.md)       | :heavy_minus_sign:                                                                                              | N/A                                                                                                             |