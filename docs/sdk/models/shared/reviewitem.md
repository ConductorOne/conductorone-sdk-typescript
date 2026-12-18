# ReviewItem

An access grant under review.

## Example Usage

```typescript
import { ReviewItem } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewItem = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `access`                                                                                      | [shared.Access](../../../sdk/models/shared/access.md)                                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `accountName`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | The account's display name.                                                                   |
| `grantedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | The review item ID.                                                                           |
| `lastUsed`                                                                                    | [shared.ReviewLastUsed](../../../sdk/models/shared/reviewlastused.md)                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `saved`                                                                                       | [shared.SavedDecision](../../../sdk/models/shared/saveddecision.md)                           | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `subject`                                                                                     | [shared.ServiceNowReviewSubject](../../../sdk/models/shared/servicenowreviewsubject.md)       | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `submitted`                                                                                   | [shared.SubmittedDecision](../../../sdk/models/shared/submitteddecision.md)                   | :heavy_minus_sign:                                                                            | N/A                                                                                           |