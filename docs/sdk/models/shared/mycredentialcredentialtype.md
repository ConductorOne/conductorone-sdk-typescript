# MyCredentialCredentialType

Type of sign-in credential (for example passkey, authenticator app, or password). Read-only.

## Example Usage

```typescript
import { MyCredentialCredentialType } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialCredentialType = "CREDENTIAL_TYPE_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CREDENTIAL_TYPE_UNSPECIFIED" | "CREDENTIAL_TYPE_PASSKEY" | "CREDENTIAL_TYPE_PASSWORD" | "CREDENTIAL_TYPE_TOTP" | "CREDENTIAL_TYPE_EMAIL_OTP" | "CREDENTIAL_TYPE_RECOVERY_CODE" | "CREDENTIAL_TYPE_DELEGATED_GOOGLE" | "CREDENTIAL_TYPE_DELEGATED_MICROSOFT" | "CREDENTIAL_TYPE_UPSTREAM_IDP" | Unrecognized<string>
```