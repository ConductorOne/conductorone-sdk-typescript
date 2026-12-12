# HomeReviewsOk

A loaded access reviews section.

## Example Usage

```typescript
import { HomeReviewsOk } from "conductorone-sdk-typescript/sdk/models/shared";

let value: HomeReviewsOk = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `hasMore`                                                             | *boolean*                                                             | :heavy_minus_sign:                                                    | True when there are more items than returned.                         |
| `items`                                                               | [shared.ReviewSummary](../../../sdk/models/shared/reviewsummary.md)[] | :heavy_minus_sign:                                                    | The first items.                                                      |