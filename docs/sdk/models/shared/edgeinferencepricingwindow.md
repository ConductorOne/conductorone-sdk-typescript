# EdgeInferencePricingWindow

EdgeInferencePricingWindow is one forward-only dated tariff window for a model.

## Example Usage

```typescript
import { EdgeInferencePricingWindow } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferencePricingWindow = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `asOf`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | Date string (YYYY-MM-DD) when the source reported this rate.                                  |
| `effectiveFrom`                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `effectiveUntil`                                                                              | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `longContextPricing`                                                                          | [shared.UsableEdgeInferencePricing](../../../sdk/models/shared/usableedgeinferencepricing.md) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `longContextThresholdTokens`                                                                  | *number*                                                                                      | :heavy_minus_sign:                                                                            | Optional prompt-token threshold above which long_context_pricing applies.                     |
| `pricing`                                                                                     | [shared.UsableEdgeInferencePricing](../../../sdk/models/shared/usableedgeinferencepricing.md) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `source`                                                                                      | [shared.Source](../../../sdk/models/shared/source.md)                                         | :heavy_minus_sign:                                                                            | Provenance of this window.                                                                    |