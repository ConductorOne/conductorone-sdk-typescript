# C1ApiAiGovernanceV1LocalMCPGovernanceServiceCheckToolCallResponse

## Example Usage

```typescript
import { C1ApiAiGovernanceV1LocalMCPGovernanceServiceCheckToolCallResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiAiGovernanceV1LocalMCPGovernanceServiceCheckToolCallResponse = {
  contentType: "<value>",
  statusCode: 255685,
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `contentType`                                                                                    | *string*                                                                                         | :heavy_check_mark:                                                                               | HTTP response content type for this operation                                                    |
| `statusCode`                                                                                     | *number*                                                                                         | :heavy_check_mark:                                                                               | HTTP response status code for this operation                                                     |
| `rawResponse`                                                                                    | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                            | :heavy_check_mark:                                                                               | Raw HTTP response; suitable for custom response parsing                                          |
| `checkToolCallResponse`                                                                          | [shared.CheckToolCallResponse](../../../sdk/models/shared/checktoolcallresponse.md)              | :heavy_minus_sign:                                                                               | CheckToolCallResponse gives the decision for one attempt, not a grant or a cached authorization. |