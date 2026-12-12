# C1ApiCustomRoleV1CustomRoleServiceCreateResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceCreateResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceCreateResponse = {
  contentType: "<value>",
  statusCode: 97902,
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                           | *string*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response content type for this operation                                                           |
| `statusCode`                                                                                            | *number*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response status code for this operation                                                            |
| `rawResponse`                                                                                           | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                   | :heavy_check_mark:                                                                                      | Raw HTTP response; suitable for custom response parsing                                                 |
| `customRoleServiceCreateResponse`                                                                       | [shared.CustomRoleServiceCreateResponse](../../../sdk/models/shared/customroleservicecreateresponse.md) | :heavy_minus_sign:                                                                                      | CustomRoleServiceCreateResponse returns the created custom role.                                        |