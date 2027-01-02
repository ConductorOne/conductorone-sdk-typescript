# InsightRiskScore

A risk score from an external security tool.

## Example Usage

```typescript
import { InsightRiskScore } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InsightRiskScore = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `factors`                                                                     | [shared.InsightRiskFactor](../../../sdk/models/shared/insightriskfactor.md)[] | :heavy_minus_sign:                                                            | The factors that contribute to the score.                                     |
| `normalizedScore`                                                             | *number*                                                                      | :heavy_minus_sign:                                                            | The score normalized to 0-100. 0 when not available.                          |
| `sourceScore`                                                                 | *string*                                                                      | :heavy_minus_sign:                                                            | The score as the tool reports it.                                             |