# ReviewSummaryStatus

The review's state for the caller, derived from the caller's progress and submissions.

## Example Usage

```typescript
import { ReviewSummaryStatus } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewSummaryStatus = "REVIEW_STATUS_NOT_STARTED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"REVIEW_STATUS_UNSPECIFIED" | "REVIEW_STATUS_NOT_STARTED" | "REVIEW_STATUS_IN_PROGRESS" | "REVIEW_STATUS_READY" | "REVIEW_STATUS_SUBMITTED" | "REVIEW_STATUS_PROCESSING" | "REVIEW_STATUS_COMPLETE" | "REVIEW_STATUS_PARTIAL" | Unrecognized<string>
```