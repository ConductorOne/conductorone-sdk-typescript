# C1ApiCustomRoleV1CustomRoleServiceDeleteResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceDeleteResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceDeleteResponse = {
  contentType: "<value>",
  statusCode: 337794,
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                           | *string*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response content type for this operation                                                           |
| `statusCode`                                                                                            | *number*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response status code for this operation                                                            |
| `rawResponse`                                                                                           | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                   | :heavy_check_mark:                                                                                      | Raw HTTP response; suitable for custom response parsing                                                 |
| `customRoleServiceDeleteResponse`                                                                       | [shared.CustomRoleServiceDeleteResponse](../../../sdk/models/shared/customroleservicedeleteresponse.md) | :heavy_minus_sign:                                                                                      | CustomRoleServiceDeleteResponse is empty.                                                               |