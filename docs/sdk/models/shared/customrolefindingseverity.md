# CustomRoleFindingSeverity

How the finding affects publishing.

## Example Usage

```typescript
import { CustomRoleFindingSeverity } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleFindingSeverity = "FINDING_SEVERITY_ACKNOWLEDGE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"FINDING_SEVERITY_UNSPECIFIED" | "FINDING_SEVERITY_BLOCKING" | "FINDING_SEVERITY_ACKNOWLEDGE" | "FINDING_SEVERITY_ADVISORY" | Unrecognized<string>
```