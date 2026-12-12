# ReviewDetail

An access review with the settings needed to complete it.

## Example Usage

```typescript
import { ReviewDetail } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewDetail = {};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `continueInC1`                                                                       | [shared.ContinueInC1](../../../sdk/models/shared/continueinc1.md)                    | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `owner`                                                                              | [shared.Person](../../../sdk/models/shared/person.md)                                | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `revokeReasonRequired`                                                               | *boolean*                                                                            | :heavy_minus_sign:                                                                   | True when at least one open item assigned to the caller requires a reason to revoke. |
| `signatureRequired`                                                                  | *boolean*                                                                            | :heavy_minus_sign:                                                                   | True when submitting requires the caller's signature.                                |
| `submission`                                                                         | [shared.ReviewSubmission](../../../sdk/models/shared/reviewsubmission.md)            | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `summary`                                                                            | [shared.ReviewSummary](../../../sdk/models/shared/reviewsummary.md)                  | :heavy_minus_sign:                                                                   | N/A                                                                                  |