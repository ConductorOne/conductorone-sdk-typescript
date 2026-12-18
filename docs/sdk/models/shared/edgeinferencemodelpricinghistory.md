# EdgeInferenceModelPricingHistory

EdgeInferenceModelPricingHistory holds the synced dated pricing windows for
 one configured (provider_id, model_id) pair on an Edge.

## Example Usage

```typescript
import { EdgeInferenceModelPricingHistory } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceModelPricingHistory = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `modelId`                                                                                       | *string*                                                                                        | :heavy_minus_sign:                                                                              | Configured upstream model identifier.                                                           |
| `providerId`                                                                                    | *string*                                                                                        | :heavy_minus_sign:                                                                              | Canonical provider identifier (e.g. "openai", "anthropic", "vertex", "bedrock").                |
| `windows`                                                                                       | [shared.EdgeInferencePricingWindow](../../../sdk/models/shared/edgeinferencepricingwindow.md)[] | :heavy_minus_sign:                                                                              | Ordered, non-overlapping forward-only pricing windows.                                          |