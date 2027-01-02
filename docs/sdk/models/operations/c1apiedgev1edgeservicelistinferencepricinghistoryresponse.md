# C1ApiEdgeV1EdgeServiceListInferencePricingHistoryResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceListInferencePricingHistoryResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceListInferencePricingHistoryResponse = {
  contentType: "<value>",
  statusCode: 194759,
};
```

## Fields

| Field                                                                                                                                 | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                         | *string*                                                                                                                              | :heavy_check_mark:                                                                                                                    | HTTP response content type for this operation                                                                                         |
| `statusCode`                                                                                                                          | *number*                                                                                                                              | :heavy_check_mark:                                                                                                                    | HTTP response status code for this operation                                                                                          |
| `rawResponse`                                                                                                                         | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                 | :heavy_check_mark:                                                                                                                    | Raw HTTP response; suitable for custom response parsing                                                                               |
| `edgeServiceListInferencePricingHistoryResponse`                                                                                      | [shared.EdgeServiceListInferencePricingHistoryResponse](../../../sdk/models/shared/edgeservicelistinferencepricinghistoryresponse.md) | :heavy_minus_sign:                                                                                                                    | EdgeServiceListInferencePricingHistoryResponse returns pricing history for current and retired inference models.                      |