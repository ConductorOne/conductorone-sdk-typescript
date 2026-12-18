# TBUsageModelBreakdown

TBUsageModelBreakdown is one (logical_model, model_target) group.

## Example Usage

```typescript
import { TBUsageModelBreakdown } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBUsageModelBreakdown = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `firstByte`                                                                         | [shared.TBUsageFirstByte](../../../sdk/models/shared/tbusagefirstbyte.md)           | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `inputTokens`                                                                       | *string*                                                                            | :heavy_minus_sign:                                                                  | The inputTokens field.                                                              |
| `logicalModel`                                                                      | *string*                                                                            | :heavy_minus_sign:                                                                  | The logicalModel field.                                                             |
| `modelTarget`                                                                       | *string*                                                                            | :heavy_minus_sign:                                                                  | The modelTarget field.                                                              |
| `observedCachedInputTokens`                                                         | [shared.TBObservedModelTokens](../../../sdk/models/shared/tbobservedmodeltokens.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `observedInputTokens`                                                               | [shared.TBObservedModelTokens](../../../sdk/models/shared/tbobservedmodeltokens.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `observedOutputTokens`                                                              | [shared.TBObservedModelTokens](../../../sdk/models/shared/tbobservedmodeltokens.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `outputTokens`                                                                      | *string*                                                                            | :heavy_minus_sign:                                                                  | The outputTokens field.                                                             |
| `requestCount`                                                                      | *string*                                                                            | :heavy_minus_sign:                                                                  | The requestCount field.                                                             |