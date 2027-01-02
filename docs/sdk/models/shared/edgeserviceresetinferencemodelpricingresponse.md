# EdgeServiceResetInferenceModelPricingResponse

EdgeServiceResetInferenceModelPricingResponse reports the reset and sync outcomes.

## Example Usage

```typescript
import { EdgeServiceResetInferenceModelPricingResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceResetInferenceModelPricingResponse = {};
```

## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `baselineReset`                                                                                                                                 | *boolean*                                                                                                                                       | :heavy_minus_sign:                                                                                                                              | Whether the prior synced pricing was cleared, even if the sync could not be requested.                                                          |
| `status`                                                                                                                                        | [shared.EdgeServiceResetInferenceModelPricingResponseStatus](../../../sdk/models/shared/edgeserviceresetinferencemodelpricingresponsestatus.md) | :heavy_minus_sign:                                                                                                                              | Whether the pricing sync was requested.                                                                                                         |