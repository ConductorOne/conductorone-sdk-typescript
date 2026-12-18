# AccessReviewState

The current lifecycle state of the campaign (e.g., draft, open, closed).

## Example Usage

```typescript
import { AccessReviewState } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AccessReviewState =
  "ACCESS_REVIEW_STATE_COPYING_RESOURCE_TYPE_SELECTIONS";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ACCESS_REVIEW_STATE_UNSPECIFIED" | "ACCESS_REVIEW_STATE_OPEN" | "ACCESS_REVIEW_STATE_CLOSED" | "ACCESS_REVIEW_STATE_PENDING" | "ACCESS_REVIEW_STATE_REVIEW" | "ACCESS_REVIEW_STATE_PREPARING" | "ACCESS_REVIEW_STATE_STARTING" | "ACCESS_REVIEW_STATE_DRAFT" | "ACCESS_REVIEW_STATE_DELETING" | "ACCESS_REVIEW_STATE_DELETED" | "ACCESS_REVIEW_STATE_RESETTING_POLICIES" | "ACCESS_REVIEW_STATE_COPYING_SETUP_ENTITLEMENTS" | "ACCESS_REVIEW_STATE_COPYING_RESOURCE_TYPE_SELECTIONS" | "ACCESS_REVIEW_STATE_CLOSING" | Unrecognized<string>
```