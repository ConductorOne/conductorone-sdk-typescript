# EdgeServiceListInferenceBillingUsageResponse

EdgeServiceListInferenceBillingUsageResponse contains one page of daily UTC
 inference billing reconciliation rows.

## Example Usage

```typescript
import { EdgeServiceListInferenceBillingUsageResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceListInferenceBillingUsageResponse = {};
```

## Fields

| Field                                                                                                                                        | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `edgeCount`                                                                                                                                  | *number*                                                                                                                                     | :heavy_minus_sign:                                                                                                                           | Number of authorized Edges included in the query scope. Zero means the<br/> caller manages no Edges, as distinct from Edges with no traffic yet. |
| `nextPageToken`                                                                                                                              | *string*                                                                                                                                     | :heavy_minus_sign:                                                                                                                           | The nextPageToken field.                                                                                                                     |
| `rows`                                                                                                                                       | [shared.TBInferenceBillingUsageRow](../../../sdk/models/shared/tbinferencebillingusagerow.md)[]                                              | :heavy_minus_sign:                                                                                                                           | The rows field.                                                                                                                              |