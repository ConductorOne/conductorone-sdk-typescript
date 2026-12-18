# C1ApiCustomRoleV1CustomRoleServiceUpdateResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceUpdateResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceUpdateResponse = {
  contentType: "<value>",
  statusCode: 96078,
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                           | *string*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response content type for this operation                                                           |
| `statusCode`                                                                                            | *number*                                                                                                | :heavy_check_mark:                                                                                      | HTTP response status code for this operation                                                            |
| `rawResponse`                                                                                           | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                   | :heavy_check_mark:                                                                                      | Raw HTTP response; suitable for custom response parsing                                                 |
| `customRoleServiceUpdateResponse`                                                                       | [shared.CustomRoleServiceUpdateResponse](../../../sdk/models/shared/customroleserviceupdateresponse.md) | :heavy_minus_sign:                                                                                      | CustomRoleServiceUpdateResponse returns the custom role at its draft.                                   |