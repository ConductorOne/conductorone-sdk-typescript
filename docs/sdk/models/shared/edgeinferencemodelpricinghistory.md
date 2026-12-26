# EdgeInferenceModelPricingHistory

EdgeInferenceModelPricingHistory holds dated pricing for one current or retired inference model on an Edge.

## Example Usage

```typescript
import { EdgeInferenceModelPricingHistory } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceModelPricingHistory = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `modelId`                                                                                       | *string*                                                                                        | :heavy_minus_sign:                                                                              | Upstream model identifier.                                                                      |
| `providerId`                                                                                    | *string*                                                                                        | :heavy_minus_sign:                                                                              | Canonical provider identifier (e.g. "openai", "anthropic", "vertex", "bedrock").                |
| `retired`                                                                                       | *boolean*                                                                                       | :heavy_minus_sign:                                                                              | True when no current target uses the model and historical custom pricing is still available.    |
| `retiredAt`                                                                                     | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)   | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `windows`                                                                                       | [shared.EdgeInferencePricingWindow](../../../sdk/models/shared/edgeinferencepricingwindow.md)[] | :heavy_minus_sign:                                                                              | Pricing windows in chronological order. Custom overrides from different targets can overlap.    |