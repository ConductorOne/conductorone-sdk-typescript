# DecideBlockedReason

Why.

## Example Usage

```typescript
import { DecideBlockedReason } from "conductorone-sdk-typescript/sdk/models/shared";

let value: DecideBlockedReason = "CANNOT_DECIDE_REASON_ALREADY_DECIDED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CANNOT_DECIDE_REASON_UNSPECIFIED" | "CANNOT_DECIDE_REASON_SELF_APPROVAL" | "CANNOT_DECIDE_REASON_ALREADY_DECIDED" | "CANNOT_DECIDE_REASON_NOT_CURRENT" | Unrecognized<string>
```