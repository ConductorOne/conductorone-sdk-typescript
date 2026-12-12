# ReportToolCallResultRequest

ReportToolCallResultRequest carries only endpoint-observed metadata, never arguments or results.

## Example Usage

```typescript
import { ReportToolCallResultRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReportToolCallResultRequest = {};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `decisionId`                                            | *string*                                                | :heavy_minus_sign:                                      | The decisionId field.                                   |
| `durationMs`                                            | *string*                                                | :heavy_minus_sign:                                      | The durationMs field.                                   |
| `outcome`                                               | [shared.Outcome](../../../sdk/models/shared/outcome.md) | :heavy_minus_sign:                                      | The outcome field.                                      |
| `phase`                                                 | [shared.Phase](../../../sdk/models/shared/phase.md)     | :heavy_minus_sign:                                      | The phase field.                                        |
| `redactionApplied`                                      | *boolean*                                               | :heavy_minus_sign:                                      | The redactionApplied field.                             |
| `requestSizeBytes`                                      | *string*                                                | :heavy_minus_sign:                                      | The requestSizeBytes field.                             |
| `responseSizeBytes`                                     | *string*                                                | :heavy_minus_sign:                                      | The responseSizeBytes field.                            |