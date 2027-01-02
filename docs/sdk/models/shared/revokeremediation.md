# RevokeRemediation

Whether a revoke decision on this item creates a revocation request, so the decision can be described accurately before and after it is submitted.

## Example Usage

```typescript
import { RevokeRemediation } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RevokeRemediation = "REVOKE_REMEDIATION_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"REVOKE_REMEDIATION_UNSPECIFIED" | "REVOKE_REMEDIATION_CREATES_REQUEST" | "REVOKE_REMEDIATION_NONE" | Unrecognized<string>
```