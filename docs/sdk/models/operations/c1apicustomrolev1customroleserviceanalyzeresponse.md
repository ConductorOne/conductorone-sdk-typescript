# C1ApiCustomRoleV1CustomRoleServiceAnalyzeResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceAnalyzeResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceAnalyzeResponse = {
  contentType: "<value>",
  statusCode: 890881,
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                             | *string*                                                                                                  | :heavy_check_mark:                                                                                        | HTTP response content type for this operation                                                             |
| `statusCode`                                                                                              | *number*                                                                                                  | :heavy_check_mark:                                                                                        | HTTP response status code for this operation                                                              |
| `rawResponse`                                                                                             | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                     | :heavy_check_mark:                                                                                        | Raw HTTP response; suitable for custom response parsing                                                   |
| `customRoleServiceAnalyzeResponse`                                                                        | [shared.CustomRoleServiceAnalyzeResponse](../../../sdk/models/shared/customroleserviceanalyzeresponse.md) | :heavy_minus_sign:                                                                                        | CustomRoleServiceAnalyzeResponse returns the findings.                                                    |