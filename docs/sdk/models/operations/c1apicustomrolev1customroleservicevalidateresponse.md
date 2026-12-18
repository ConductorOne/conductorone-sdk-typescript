# C1ApiCustomRoleV1CustomRoleServiceValidateResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceValidateResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceValidateResponse = {
  contentType: "<value>",
  statusCode: 379720,
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                               | *string*                                                                                                    | :heavy_check_mark:                                                                                          | HTTP response content type for this operation                                                               |
| `statusCode`                                                                                                | *number*                                                                                                    | :heavy_check_mark:                                                                                          | HTTP response status code for this operation                                                                |
| `rawResponse`                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                       | :heavy_check_mark:                                                                                          | Raw HTTP response; suitable for custom response parsing                                                     |
| `customRoleServiceValidateResponse`                                                                         | [shared.CustomRoleServiceValidateResponse](../../../sdk/models/shared/customroleservicevalidateresponse.md) | :heavy_minus_sign:                                                                                          | CustomRoleServiceValidateResponse returns the findings and, for a saved version, the version.               |