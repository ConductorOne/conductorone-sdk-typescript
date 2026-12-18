# ReviewSummary

An access review in a list.

## Example Usage

```typescript
import { ReviewSummary } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewSummary = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `displayName`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | The review name.                                                                              |
| `dueAt`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | The review ID.                                                                                |
| `progress`                                                                                    | [shared.ReviewProgress](../../../sdk/models/shared/reviewprogress.md)                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [shared.ReviewSummaryStatus](../../../sdk/models/shared/reviewsummarystatus.md)               | :heavy_minus_sign:                                                                            | The review's state for the caller, derived from the caller's progress and submissions.        |