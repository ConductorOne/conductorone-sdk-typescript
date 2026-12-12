# ReviewSubmission

A ConductorOne review submission. Completed decisions do not imply that resulting revocation requests have finished.

## Example Usage

```typescript
import { ReviewSubmission } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewSubmission = {};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `errorCount`                                                                                               | *number*                                                                                                   | :heavy_minus_sign:                                                                                         | Number of decisions that failed processing.                                                                |
| `id`                                                                                                       | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | The existing campaign submission ID.                                                                       |
| `state`                                                                                                    | [shared.ReviewSubmissionState](../../../sdk/models/shared/reviewsubmissionstate.md)                        | :heavy_minus_sign:                                                                                         | The submission's current state, including waiting for signature, locking and processing.                   |
| `successCount`                                                                                             | *number*                                                                                                   | :heavy_minus_sign:                                                                                         | Number of decisions successfully processed.                                                                |
| `supersededCount`                                                                                          | *number*                                                                                                   | :heavy_minus_sign:                                                                                         | Number of decisions superseded by changes to their review items.                                           |
| `totalCount`                                                                                               | *number*                                                                                                   | :heavy_minus_sign:                                                                                         | Number of decisions in the submission. Provisional until locking finishes; locking recounts what it locks. |