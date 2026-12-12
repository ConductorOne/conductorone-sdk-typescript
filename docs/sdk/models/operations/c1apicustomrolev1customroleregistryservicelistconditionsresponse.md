# C1ApiCustomRoleV1CustomRoleRegistryServiceListConditionsResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleRegistryServiceListConditionsResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleRegistryServiceListConditionsResponse = {
  contentType: "<value>",
  statusCode: 800671,
};
```

## Fields

| Field                                                                                                                                   | Type                                                                                                                                    | Required                                                                                                                                | Description                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                           | *string*                                                                                                                                | :heavy_check_mark:                                                                                                                      | HTTP response content type for this operation                                                                                           |
| `statusCode`                                                                                                                            | *number*                                                                                                                                | :heavy_check_mark:                                                                                                                      | HTTP response status code for this operation                                                                                            |
| `rawResponse`                                                                                                                           | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                   | :heavy_check_mark:                                                                                                                      | Raw HTTP response; suitable for custom response parsing                                                                                 |
| `customRoleRegistryServiceListConditionsResponse`                                                                                       | [shared.CustomRoleRegistryServiceListConditionsResponse](../../../sdk/models/shared/customroleregistryservicelistconditionsresponse.md) | :heavy_minus_sign:                                                                                                                      | CustomRoleRegistryServiceListConditionsResponse returns every matching condition.                                                       |