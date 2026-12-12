# MyCredential

MyCredential represents a sign-in credential enrolled for the currently authenticated user.

This message contains a oneof named details. Only a single field of the following list may be set at a time:
  - passkey


## Example Usage

```typescript
import { MyCredential } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredential = {};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `canDelete`                                                                                                               | *boolean*                                                                                                                 | :heavy_minus_sign:                                                                                                        | Whether the user may remove this credential without locking themselves out under the effective sign-in policy. Read-only. |
| `createdAt`                                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                             | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |
| `credentialType`                                                                                                          | [shared.MyCredentialCredentialType](../../../sdk/models/shared/mycredentialcredentialtype.md)                             | :heavy_minus_sign:                                                                                                        | Type of sign-in credential (for example passkey, authenticator app, or password). Read-only.                              |
| `displayName`                                                                                                             | *string*                                                                                                                  | :heavy_minus_sign:                                                                                                        | Human-readable name for this credential.                                                                                  |
| `id`                                                                                                                      | *string*                                                                                                                  | :heavy_minus_sign:                                                                                                        | Unique identifier for this credential. Read-only.                                                                         |
| `lastUsedAt`                                                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                             | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |
| `passkey`                                                                                                                 | [shared.MyPasskeyDetails](../../../sdk/models/shared/mypasskeydetails.md)                                                 | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |
| `updatedAt`                                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                             | :heavy_minus_sign:                                                                                                        | N/A                                                                                                                       |