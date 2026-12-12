# UserCredentialsServiceListResponse

UserCredentialsServiceListResponse returns non-secret credential metadata and policy context for the target user.

## Example Usage

```typescript
import { UserCredentialsServiceListResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserCredentialsServiceListResponse = {};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `credentials`                                                                                                     | [shared.UserCredential](../../../sdk/models/shared/usercredential.md)[]                                           | :heavy_minus_sign:                                                                                                | Non-secret metadata for the user's sign-in credentials, ordered with active credentials first, then newest first. |
| `effectivePolicies`                                                                                               | [shared.UserEffectivePolicies](../../../sdk/models/shared/usereffectivepolicies.md)                               | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |
| `localDirectoryMemberships`                                                                                       | [shared.UserLocalDirectoryMembership](../../../sdk/models/shared/userlocaldirectorymembership.md)[]               | :heavy_minus_sign:                                                                                                | Non-deleted local directory memberships associated with the user.                                                 |
| `nativeSignInEligible`                                                                                            | *boolean*                                                                                                         | :heavy_minus_sign:                                                                                                | Whether the user is currently eligible for ConductorOne native sign-in.                                           |
| `pendingReset`                                                                                                    | [shared.UserPendingSignInReset](../../../sdk/models/shared/userpendingsigninreset.md)                             | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |