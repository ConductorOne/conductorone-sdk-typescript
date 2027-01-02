# EdgeServiceListInferencePricingHistoryResponse

EdgeServiceListInferencePricingHistoryResponse returns pricing history for current and retired inference models.

## Example Usage

```typescript
import { EdgeServiceListInferencePricingHistoryResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceListInferencePricingHistoryResponse = {};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `models`                                                                                                    | [shared.EdgeInferenceModelPricingHistory](../../../sdk/models/shared/edgeinferencemodelpricinghistory.md)[] | :heavy_minus_sign:                                                                                          | Inference models on this Edge with pricing history.                                                         |