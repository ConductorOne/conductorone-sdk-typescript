# C1ApiCustomRoleV1CustomRoleServiceListResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceListResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceListResponse = {
  contentType: "<value>",
  statusCode: 727746,
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                       | *string*                                                                                            | :heavy_check_mark:                                                                                  | HTTP response content type for this operation                                                       |
| `statusCode`                                                                                        | *number*                                                                                            | :heavy_check_mark:                                                                                  | HTTP response status code for this operation                                                        |
| `rawResponse`                                                                                       | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                               | :heavy_check_mark:                                                                                  | Raw HTTP response; suitable for custom response parsing                                             |
| `customRoleServiceListResponse`                                                                     | [shared.CustomRoleServiceListResponse](../../../sdk/models/shared/customroleservicelistresponse.md) | :heavy_minus_sign:                                                                                  | CustomRoleServiceListResponse returns one page of custom roles.                                     |