# ExperienceServiceSearchReviewsResponse

The ExperienceServiceSearchReviewsResponse message returns one page of reviews, in ConductorOne's reviewer list order: most assigned items first, then latest due date.

## Example Usage

```typescript
import { ExperienceServiceSearchReviewsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchReviewsResponse = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `nextPageToken`                                                       | *string*                                                              | :heavy_minus_sign:                                                    | The token for the next page. Empty when there are no more results.    |
| `reviews`                                                             | [shared.ReviewSummary](../../../sdk/models/shared/reviewsummary.md)[] | :heavy_minus_sign:                                                    | The reviews.                                                          |