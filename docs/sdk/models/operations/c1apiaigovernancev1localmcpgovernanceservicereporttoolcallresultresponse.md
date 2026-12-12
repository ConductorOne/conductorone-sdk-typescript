# C1ApiAiGovernanceV1LocalMCPGovernanceServiceReportToolCallResultResponse

## Example Usage

```typescript
import { C1ApiAiGovernanceV1LocalMCPGovernanceServiceReportToolCallResultResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value:
  C1ApiAiGovernanceV1LocalMCPGovernanceServiceReportToolCallResultResponse = {
    contentType: "<value>",
    statusCode: 991259,
  };
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                     | *string*                                                                                          | :heavy_check_mark:                                                                                | HTTP response content type for this operation                                                     |
| `statusCode`                                                                                      | *number*                                                                                          | :heavy_check_mark:                                                                                | HTTP response status code for this operation                                                      |
| `rawResponse`                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                             | :heavy_check_mark:                                                                                | Raw HTTP response; suitable for custom response parsing                                           |
| `reportToolCallResultResponse`                                                                    | [shared.ReportToolCallResultResponse](../../../sdk/models/shared/reporttoolcallresultresponse.md) | :heavy_minus_sign:                                                                                | Successful response                                                                               |