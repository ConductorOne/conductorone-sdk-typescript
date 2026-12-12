# MyCredentialsServiceStartEnrollmentRequestCredentialType

Type of credential to enroll. Must be one of the user's allowed_enrollment_types.

## Example Usage

```typescript
import { MyCredentialsServiceStartEnrollmentRequestCredentialType } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialsServiceStartEnrollmentRequestCredentialType =
  "CREDENTIAL_TYPE_PASSKEY";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CREDENTIAL_TYPE_UNSPECIFIED" | "CREDENTIAL_TYPE_PASSKEY" | "CREDENTIAL_TYPE_PASSWORD" | "CREDENTIAL_TYPE_TOTP" | "CREDENTIAL_TYPE_EMAIL_OTP" | "CREDENTIAL_TYPE_RECOVERY_CODE" | "CREDENTIAL_TYPE_DELEGATED_GOOGLE" | "CREDENTIAL_TYPE_DELEGATED_MICROSOFT" | "CREDENTIAL_TYPE_UPSTREAM_IDP" | Unrecognized<string>
```