# UserCredentialStatus

Current administrative lifecycle state of this credential. Read-only.

## Example Usage

```typescript
import { UserCredentialStatus } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserCredentialStatus = "USER_CREDENTIAL_STATUS_EXPIRED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"USER_CREDENTIAL_STATUS_UNSPECIFIED" | "USER_CREDENTIAL_STATUS_ACTIVE" | "USER_CREDENTIAL_STATUS_DISABLED" | "USER_CREDENTIAL_STATUS_EXPIRED" | "USER_CREDENTIAL_STATUS_REVOKED" | Unrecognized<string>
```