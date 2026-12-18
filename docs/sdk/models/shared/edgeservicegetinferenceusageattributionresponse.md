# EdgeServiceGetInferenceUsageAttributionResponse

The EdgeServiceGetInferenceUsageAttributionResponse message.

## Example Usage

```typescript
import { EdgeServiceGetInferenceUsageAttributionResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceGetInferenceUsageAttributionResponse = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `rows`                                                                                  | [shared.TBUsageAttributionRow](../../../sdk/models/shared/tbusageattributionrow.md)[]   | :heavy_minus_sign:                                                                      | Highest estimated costs first, breaking ties by token usage and then by attribution ID. |
| `totals`                                                                                | [shared.TBUsageAttributionRow](../../../sdk/models/shared/tbusageattributionrow.md)     | :heavy_minus_sign:                                                                      | N/A                                                                                     |