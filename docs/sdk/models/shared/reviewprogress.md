# ReviewProgress

The caller's progress in an access review, as shown in ConductorOne. Decisions locked by an in-flight submission are counted in total but in neither submitted nor saved until their items complete.

## Example Usage

```typescript
import { ReviewProgress } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewProgress = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `asOf`                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `saved`                                                                                       | *number*                                                                                      | :heavy_minus_sign:                                                                            | The number of saved decisions that are not submitted.                                         |
| `submitted`                                                                                   | *number*                                                                                      | :heavy_minus_sign:                                                                            | The number of items the caller completed.                                                     |
| `total`                                                                                       | *number*                                                                                      | :heavy_minus_sign:                                                                            | The number of open items assigned to the caller plus the items the caller completed.          |