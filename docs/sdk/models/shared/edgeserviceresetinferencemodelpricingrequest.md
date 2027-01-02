# EdgeServiceResetInferenceModelPricingRequest

EdgeServiceResetInferenceModelPricingRequest identifies an active model on an Edge.

## Example Usage

```typescript
import { EdgeServiceResetInferenceModelPricingRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceResetInferenceModelPricingRequest = {};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `modelId`                                           | *string*                                            | :heavy_minus_sign:                                  | Upstream model identifier from Pricing History.     |
| `providerId`                                        | *string*                                            | :heavy_minus_sign:                                  | Canonical provider identifier from Pricing History. |