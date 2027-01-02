# C1ApiEdgeV1EdgeServiceResetInferenceModelPricingResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceResetInferenceModelPricingResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceResetInferenceModelPricingResponse = {
  contentType: "<value>",
  statusCode: 930275,
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                       | *string*                                                                                                                            | :heavy_check_mark:                                                                                                                  | HTTP response content type for this operation                                                                                       |
| `statusCode`                                                                                                                        | *number*                                                                                                                            | :heavy_check_mark:                                                                                                                  | HTTP response status code for this operation                                                                                        |
| `rawResponse`                                                                                                                       | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                               | :heavy_check_mark:                                                                                                                  | Raw HTTP response; suitable for custom response parsing                                                                             |
| `edgeServiceResetInferenceModelPricingResponse`                                                                                     | [shared.EdgeServiceResetInferenceModelPricingResponse](../../../sdk/models/shared/edgeserviceresetinferencemodelpricingresponse.md) | :heavy_minus_sign:                                                                                                                  | EdgeServiceResetInferenceModelPricingResponse reports the reset and sync outcomes.                                                  |