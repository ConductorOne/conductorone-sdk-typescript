# EdgeServiceListInferencePricingHistoryResponse

EdgeServiceListInferencePricingHistoryResponse returns the synced pricing
 history for the Edge's configured inference models.

## Example Usage

```typescript
import { EdgeServiceListInferencePricingHistoryResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceListInferencePricingHistoryResponse = {};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `models`                                                                                                    | [shared.EdgeInferenceModelPricingHistory](../../../sdk/models/shared/edgeinferencemodelpricinghistory.md)[] | :heavy_minus_sign:                                                                                          | Pricing history entries for models configured on this Edge that have synced windows.                        |