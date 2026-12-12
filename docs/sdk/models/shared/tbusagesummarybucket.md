# TBUsageSummaryBucket

TBUsageSummaryBucket is one point in GetUsageSummary's time series.

## Example Usage

```typescript
import { TBUsageSummaryBucket } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBUsageSummaryBucket = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `bucketStart`                                                                                 | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `inputTokens`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | The inputTokens field.                                                                        |
| `outcomeCounts`                                                                               | Record<string, *string*>                                                                      | :heavy_minus_sign:                                                                            | Recorded root inference flows counted by outcome class in this bucket.                        |
| `outputTokens`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | The outputTokens field.                                                                       |