# C1ApiEdgeV1EdgeServiceRefreshInferenceModelDiscoveryResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceRefreshInferenceModelDiscoveryResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceRefreshInferenceModelDiscoveryResponse = {
  contentType: "<value>",
  statusCode: 575704,
};
```

## Fields

| Field                                                                                                                                       | Type                                                                                                                                        | Required                                                                                                                                    | Description                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                               | *string*                                                                                                                                    | :heavy_check_mark:                                                                                                                          | HTTP response content type for this operation                                                                                               |
| `statusCode`                                                                                                                                | *number*                                                                                                                                    | :heavy_check_mark:                                                                                                                          | HTTP response status code for this operation                                                                                                |
| `rawResponse`                                                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                       | :heavy_check_mark:                                                                                                                          | Raw HTTP response; suitable for custom response parsing                                                                                     |
| `edgeServiceRefreshInferenceModelDiscoveryResponse`                                                                                         | [shared.EdgeServiceRefreshInferenceModelDiscoveryResponse](../../../sdk/models/shared/edgeservicerefreshinferencemodeldiscoveryresponse.md) | :heavy_minus_sign:                                                                                                                          | EdgeServiceRefreshInferenceModelDiscoveryResponse reports the refresh outcome.                                                              |