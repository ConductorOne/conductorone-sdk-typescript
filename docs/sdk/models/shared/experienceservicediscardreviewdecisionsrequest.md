# ExperienceServiceDiscardReviewDecisionsRequest

The ExperienceServiceDiscardReviewDecisionsRequest message discards saved decisions. Submitted decisions are not affected.

## Example Usage

```typescript
import { ExperienceServiceDiscardReviewDecisionsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceDiscardReviewDecisionsRequest = {};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `itemIds`                                                  | *string*[]                                                 | :heavy_minus_sign:                                         | The items whose saved decisions to discard, from 1 to 100. |
| `reviewId`                                                 | *string*                                                   | :heavy_minus_sign:                                         | The review ID.                                             |