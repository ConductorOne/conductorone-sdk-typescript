# ExperienceServiceListReviewItemsResponse

The ExperienceServiceListReviewItemsResponse message returns one page of review items.

## Example Usage

```typescript
import { ExperienceServiceListReviewItemsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceListReviewItemsResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `items`                                                            | [shared.ReviewItem](../../../sdk/models/shared/reviewitem.md)[]    | :heavy_minus_sign:                                                 | The items.                                                         |
| `nextPageToken`                                                    | *string*                                                           | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |