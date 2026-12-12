# C1ApiCustomRoleV1CustomRoleServiceGetResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceGetResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceGetResponse = {
  contentType: "<value>",
  statusCode: 14371,
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                     | *string*                                                                                          | :heavy_check_mark:                                                                                | HTTP response content type for this operation                                                     |
| `statusCode`                                                                                      | *number*                                                                                          | :heavy_check_mark:                                                                                | HTTP response status code for this operation                                                      |
| `rawResponse`                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                             | :heavy_check_mark:                                                                                | Raw HTTP response; suitable for custom response parsing                                           |
| `customRoleServiceGetResponse`                                                                    | [shared.CustomRoleServiceGetResponse](../../../sdk/models/shared/customroleservicegetresponse.md) | :heavy_minus_sign:                                                                                | CustomRoleServiceGetResponse returns the custom role at the selected version.                     |