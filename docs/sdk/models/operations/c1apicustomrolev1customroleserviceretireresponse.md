# C1ApiCustomRoleV1CustomRoleServiceRetireResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceRetireResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceRetireResponse = {
  contentType: "<value>",
  statusCode: 616217,
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                           | *string*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response content type for this operation                                                           |
| `statusCode`                                                                                            | *number*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response status code for this operation                                                            |
| `rawResponse`                                                                                           | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                   | :heavy_check_mark:                                                                                      | Raw HTTP response; suitable for custom response parsing                                                 |
| `customRoleServiceRetireResponse`                                                                       | [shared.CustomRoleServiceRetireResponse](../../../sdk/models/shared/customroleserviceretireresponse.md) | :heavy_minus_sign:                                                                                      | CustomRoleServiceRetireResponse returns the custom role at its retired version.                         |