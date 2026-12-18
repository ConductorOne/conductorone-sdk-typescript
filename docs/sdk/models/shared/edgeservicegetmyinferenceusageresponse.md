# EdgeServiceGetMyInferenceUsageResponse

EdgeServiceGetMyInferenceUsageResponse contains the calling user's inference
 usage totals and per-bucket breakdown rows.

## Example Usage

```typescript
import { EdgeServiceGetMyInferenceUsageResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceGetMyInferenceUsageResponse = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `bucket`                                                                                      | [shared.Bucket](../../../sdk/models/shared/bucket.md)                                         | :heavy_minus_sign:                                                                            | The bucket field.                                                                             |
| `pricingAsOf`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | ISO 8601 date of the latest tariff rate in the pricing catalog.                               |
| `rows`                                                                                        | [shared.TBMyInferenceUsageRow](../../../sdk/models/shared/tbmyinferenceusagerow.md)[]         | :heavy_minus_sign:                                                                            | The rows field.                                                                               |
| `totals`                                                                                      | [shared.TBMyInferenceUsageTotals](../../../sdk/models/shared/tbmyinferenceusagetotals.md)     | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `windowSince`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `windowUntil`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |