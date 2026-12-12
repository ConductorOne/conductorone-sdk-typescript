# ExperienceServiceSaveReviewDecisionsResponse

The ExperienceServiceSaveReviewDecisionsResponse message returns each item's saved decision as read back after saving, or why it was not saved. Saving does not submit decisions.

## Example Usage

```typescript
import { ExperienceServiceSaveReviewDecisionsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSaveReviewDecisionsResponse = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `results`                                                                           | [shared.ReviewDecisionResult](../../../sdk/models/shared/reviewdecisionresult.md)[] | :heavy_minus_sign:                                                                  | One result per input item, in input order.                                          |