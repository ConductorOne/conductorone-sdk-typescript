# UserCriteriaScope

The UserCriteriaScope message.

## Example Usage

```typescript
import { UserCriteriaScope } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserCriteriaScope = {};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `groupAppEntitlementsRef`                                                                                                         | [shared.AppEntitlementRef](../../../sdk/models/shared/appentitlementref.md)[]                                                     | :heavy_minus_sign:                                                                                                                | Scopes to members of these group entitlements. Accepts at most 10 group entitlement<br/> references; requests with more are rejected. |
| `managerUserIds`                                                                                                                  | *string*[]                                                                                                                        | :heavy_minus_sign:                                                                                                                | Scopes to the direct reports of these managers. Accepts at most 32 manager user IDs.                                              |
| `multiUserProfileAttributes`                                                                                                      | Record<string, [shared.IncludedUserAttributeValues](../../../sdk/models/shared/includeduserattributevalues.md)>                   | :heavy_minus_sign:                                                                                                                | The multiUserProfileAttributes field.                                                                                             |
| `userStatus`                                                                                                                      | [shared.UserStatus](../../../sdk/models/shared/userstatus.md)[]                                                                   | :heavy_minus_sign:                                                                                                                | The userStatus field.                                                                                                             |