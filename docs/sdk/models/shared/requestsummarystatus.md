# RequestSummaryStatus

The request's status.

## Example Usage

```typescript
import { RequestSummaryStatus } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestSummaryStatus = "REQUEST_STATUS_AWAITING_ASSIGNEE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"REQUEST_STATUS_UNSPECIFIED" | "REQUEST_STATUS_SUBMITTED" | "REQUEST_STATUS_NEEDS_INFORMATION" | "REQUEST_STATUS_PENDING_APPROVAL" | "REQUEST_STATUS_PROVISIONING" | "REQUEST_STATUS_GRANTED" | "REQUEST_STATUS_NOT_CONFIRMED" | "REQUEST_STATUS_DENIED" | "REQUEST_STATUS_WITHDRAWN" | "REQUEST_STATUS_EXPIRED" | "REQUEST_STATUS_FAILED" | "REQUEST_STATUS_REVOKE_PENDING" | "REQUEST_STATUS_REVOKED" | "REQUEST_STATUS_AWAITING_ASSIGNEE" | Unrecognized<string>
```