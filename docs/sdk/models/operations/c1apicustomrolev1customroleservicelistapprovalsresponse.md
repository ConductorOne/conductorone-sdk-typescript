# C1ApiCustomRoleV1CustomRoleServiceListApprovalsResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceListApprovalsResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceListApprovalsResponse = {
  contentType: "<value>",
  statusCode: 100952,
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                         | *string*                                                                                                              | :heavy_check_mark:                                                                                                    | HTTP response content type for this operation                                                                         |
| `statusCode`                                                                                                          | *number*                                                                                                              | :heavy_check_mark:                                                                                                    | HTTP response status code for this operation                                                                          |
| `rawResponse`                                                                                                         | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                 | :heavy_check_mark:                                                                                                    | Raw HTTP response; suitable for custom response parsing                                                               |
| `customRoleServiceListApprovalsResponse`                                                                              | [shared.CustomRoleServiceListApprovalsResponse](../../../sdk/models/shared/customroleservicelistapprovalsresponse.md) | :heavy_minus_sign:                                                                                                    | CustomRoleServiceListApprovalsResponse returns one page of approvals.                                                 |