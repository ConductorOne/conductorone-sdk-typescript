# ReviewSubmissionState

The submission's current state, including waiting for signature, locking and processing.

## Example Usage

```typescript
import { ReviewSubmissionState } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewSubmissionState = "REVIEW_SUBMISSION_STATE_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"REVIEW_SUBMISSION_STATE_UNSPECIFIED" | "REVIEW_SUBMISSION_STATE_WAITING_FOR_SIGNATURE" | "REVIEW_SUBMISSION_STATE_PENDING" | "REVIEW_SUBMISSION_STATE_PROCESSING" | "REVIEW_SUBMISSION_STATE_COMPLETED" | "REVIEW_SUBMISSION_STATE_PARTIAL" | "REVIEW_SUBMISSION_STATE_ERROR" | "REVIEW_SUBMISSION_STATE_LOCKING" | Unrecognized<string>
```