# ExperienceServiceDiscardReviewDecisionsResponse

The ExperienceServiceDiscardReviewDecisionsResponse message returns each item's discard result as read back after discarding. Decisions already locked for submission are not discarded.

## Example Usage

```typescript
import { ExperienceServiceDiscardReviewDecisionsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceDiscardReviewDecisionsResponse = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `results`                                                                           | [shared.ReviewDecisionResult](../../../sdk/models/shared/reviewdecisionresult.md)[] | :heavy_minus_sign:                                                                  | One result per input item, in input order.                                          |