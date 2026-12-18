# C1ApiAiGovernanceV1ClaudeMCPHookServiceHandleResponse

## Example Usage

```typescript
import { C1ApiAiGovernanceV1ClaudeMCPHookServiceHandleResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiAiGovernanceV1ClaudeMCPHookServiceHandleResponse = {
  contentType: "<value>",
  statusCode: 339754,
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `contentType`                                                                       | *string*                                                                            | :heavy_check_mark:                                                                  | HTTP response content type for this operation                                       |
| `statusCode`                                                                        | *number*                                                                            | :heavy_check_mark:                                                                  | HTTP response status code for this operation                                        |
| `rawResponse`                                                                       | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)               | :heavy_check_mark:                                                                  | Raw HTTP response; suitable for custom response parsing                             |
| `claudeMCPHookResponse`                                                             | [shared.ClaudeMCPHookResponse](../../../sdk/models/shared/claudemcphookresponse.md) | :heavy_minus_sign:                                                                  | ClaudeMCPHookResponse follows Claude Code's native JSON response format.            |