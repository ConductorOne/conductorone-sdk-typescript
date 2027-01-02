# InsightRiskFactor

A factor that contributes to a risk score.

## Example Usage

```typescript
import { InsightRiskFactor } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InsightRiskFactor = {};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `description`                                  | *string*                                       | :heavy_minus_sign:                             | What the factor is.                            |
| `severity`                                     | *string*                                       | :heavy_minus_sign:                             | The factor's severity, as the tool reports it. |