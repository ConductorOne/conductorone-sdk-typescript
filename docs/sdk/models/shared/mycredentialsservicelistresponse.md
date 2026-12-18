# MyCredentialsServiceListResponse

MyCredentialsServiceListResponse returns the authenticated user's credentials and self-management capabilities.

## Example Usage

```typescript
import { MyCredentialsServiceListResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialsServiceListResponse = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `allowedEnrollmentTypes`                                                                       | [shared.AllowedEnrollmentTypes](../../../sdk/models/shared/allowedenrollmenttypes.md)[]        | :heavy_minus_sign:                                                                             | Credential types the authenticated user is permitted to enroll under their effective policies. |
| `canManage`                                                                                    | *boolean*                                                                                      | :heavy_minus_sign:                                                                             | Whether the authenticated user can manage native sign-in credentials in ConductorOne.          |
| `credentials`                                                                                  | [shared.MyCredential](../../../sdk/models/shared/mycredential.md)[]                            | :heavy_minus_sign:                                                                             | Active native sign-in credentials enrolled for the authenticated user.                         |
| `mutationAuthenticationExpiresAt`                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)  | :heavy_minus_sign:                                                                             | N/A                                                                                            |