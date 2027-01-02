# C1ApiEdgeV1EdgeServiceRefreshInferencePricingResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceRefreshInferencePricingResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceRefreshInferencePricingResponse = {
  contentType: "<value>",
  statusCode: 113727,
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                 | *string*                                                                                                                      | :heavy_check_mark:                                                                                                            | HTTP response content type for this operation                                                                                 |
| `statusCode`                                                                                                                  | *number*                                                                                                                      | :heavy_check_mark:                                                                                                            | HTTP response status code for this operation                                                                                  |
| `rawResponse`                                                                                                                 | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                         | :heavy_check_mark:                                                                                                            | Raw HTTP response; suitable for custom response parsing                                                                       |
| `edgeServiceRefreshInferencePricingResponse`                                                                                  | [shared.EdgeServiceRefreshInferencePricingResponse](../../../sdk/models/shared/edgeservicerefreshinferencepricingresponse.md) | :heavy_minus_sign:                                                                                                            | EdgeServiceRefreshInferencePricingResponse reports the sync outcome.                                                          |