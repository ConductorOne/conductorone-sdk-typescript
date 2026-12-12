# ExperienceServiceSaveReviewDecisionsRequest

The ExperienceServiceSaveReviewDecisionsRequest message saves decisions without submitting them.

## Example Usage

```typescript
import { ExperienceServiceSaveReviewDecisionsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSaveReviewDecisionsRequest = {};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `decisions`                                                            | [shared.DecisionInput](../../../sdk/models/shared/decisioninput.md)[]  | :heavy_minus_sign:                                                     | The decisions to save, from 1 to 100. Each item is checked separately. |
| `reviewId`                                                             | *string*                                                               | :heavy_minus_sign:                                                     | The review ID.                                                         |