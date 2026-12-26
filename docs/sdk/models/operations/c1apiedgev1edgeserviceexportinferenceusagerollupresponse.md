# C1ApiEdgeV1EdgeServiceExportInferenceUsageRollupResponse

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceExportInferenceUsageRollupResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceExportInferenceUsageRollupResponse = {
  contentType: "<value>",
  statusCode: 185887,
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                       | *string*                                                                                                                            | :heavy_check_mark:                                                                                                                  | HTTP response content type for this operation                                                                                       |
| `statusCode`                                                                                                                        | *number*                                                                                                                            | :heavy_check_mark:                                                                                                                  | HTTP response status code for this operation                                                                                        |
| `rawResponse`                                                                                                                       | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                               | :heavy_check_mark:                                                                                                                  | Raw HTTP response; suitable for custom response parsing                                                                             |
| `edgeServiceExportInferenceUsageRollupResponse`                                                                                     | [shared.EdgeServiceExportInferenceUsageRollupResponse](../../../sdk/models/shared/edgeserviceexportinferenceusagerollupresponse.md) | :heavy_minus_sign:                                                                                                                  | EdgeServiceExportInferenceUsageRollupResponse carries the generated export file.                                                    |