# C1ApiEdgeV1EdgeServiceGetMyInferenceUsageResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceGetMyInferenceUsageResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceGetMyInferenceUsageResponse = {
  contentType: "<value>",
  statusCode: 971546,
};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                             | *string*                                                                                                                  | :heavy_check_mark:                                                                                                        | HTTP response content type for this operation                                                                             |
| `statusCode`                                                                                                              | *number*                                                                                                                  | :heavy_check_mark:                                                                                                        | HTTP response status code for this operation                                                                              |
| `rawResponse`                                                                                                             | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                     | :heavy_check_mark:                                                                                                        | Raw HTTP response; suitable for custom response parsing                                                                   |
| `edgeServiceGetMyInferenceUsageResponse`                                                                                  | [shared.EdgeServiceGetMyInferenceUsageResponse](../../../sdk/models/shared/edgeservicegetmyinferenceusageresponse.md)     | :heavy_minus_sign:                                                                                                        | EdgeServiceGetMyInferenceUsageResponse contains the calling user's inference<br/> usage totals and per-bucket breakdown rows. |