# SubmittedFailedReason

Why the decision failed.

## Example Usage

```typescript
import { SubmittedFailedReason } from "conductorone-sdk-typescript/sdk/models/shared";

let value: SubmittedFailedReason = "FAILURE_REASON_TIMED_OUT";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"FAILURE_REASON_UNSPECIFIED" | "FAILURE_REASON_INTERNAL" | "FAILURE_REASON_UPSTREAM_UNAVAILABLE" | "FAILURE_REASON_PROVISIONING_FAILED" | "FAILURE_REASON_TIMED_OUT" | Unrecognized<string>
```