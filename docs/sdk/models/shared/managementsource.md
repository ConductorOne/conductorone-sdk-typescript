# ManagementSource

Authority that manages this credential (ConductorOne or an external identity provider). Read-only.

## Example Usage

```typescript
import { ManagementSource } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ManagementSource = "USER_CREDENTIAL_MANAGEMENT_SOURCE_C1";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"USER_CREDENTIAL_MANAGEMENT_SOURCE_UNSPECIFIED" | "USER_CREDENTIAL_MANAGEMENT_SOURCE_C1" | "USER_CREDENTIAL_MANAGEMENT_SOURCE_EXTERNAL_IDP" | Unrecognized<string>
```