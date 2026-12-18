# C1ApiCustomRoleV1CustomRoleRegistryServiceListActionsResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleRegistryServiceListActionsResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleRegistryServiceListActionsResponse = {
  contentType: "<value>",
  statusCode: 797679,
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                     | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | HTTP response content type for this operation                                                                                     |
| `statusCode`                                                                                                                      | *number*                                                                                                                          | :heavy_check_mark:                                                                                                                | HTTP response status code for this operation                                                                                      |
| `rawResponse`                                                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                             | :heavy_check_mark:                                                                                                                | Raw HTTP response; suitable for custom response parsing                                                                           |
| `customRoleRegistryServiceListActionsResponse`                                                                                    | [shared.CustomRoleRegistryServiceListActionsResponse](../../../sdk/models/shared/customroleregistryservicelistactionsresponse.md) | :heavy_minus_sign:                                                                                                                | CustomRoleRegistryServiceListActionsResponse returns one page of actions.                                                         |