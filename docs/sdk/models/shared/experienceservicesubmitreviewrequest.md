# ExperienceServiceSubmitReviewRequest

The ExperienceServiceSubmitReviewRequest message submits all of the caller's saved, unlocked decisions in this campaign, as ConductorOne does. It does not accept an arbitrary item set. Decisions are locked asynchronously after acceptance, so decisions saved or discarded before locking finishes can change what is submitted. Fails with FAILED_PRECONDITION when a submission is already in progress or no decisions are saved. Reviews requiring a signature must be completed in the ConductorOne web app.

## Example Usage

```typescript
import { ExperienceServiceSubmitReviewRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSubmitReviewRequest = {};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `reviewId`         | *string*           | :heavy_minus_sign: | The review ID.     |