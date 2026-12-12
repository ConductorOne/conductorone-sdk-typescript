# ActivityFailedReason

Why the request failed.

## Example Usage

```typescript
import { ActivityFailedReason } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActivityFailedReason = "FAILURE_REASON_UPSTREAM_UNAVAILABLE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"FAILURE_REASON_UNSPECIFIED" | "FAILURE_REASON_INTERNAL" | "FAILURE_REASON_UPSTREAM_UNAVAILABLE" | "FAILURE_REASON_PROVISIONING_FAILED" | "FAILURE_REASON_TIMED_OUT" | Unrecognized<string>
```