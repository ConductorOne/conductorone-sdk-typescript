# C1ApiCustomRoleV1CustomRoleServiceSimulateResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceSimulateResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceSimulateResponse = {
  contentType: "<value>",
  statusCode: 200509,
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                               | *string*                                                                                                    | :heavy_check_mark:                                                                                          | HTTP response content type for this operation                                                               |
| `statusCode`                                                                                                | *number*                                                                                                    | :heavy_check_mark:                                                                                          | HTTP response status code for this operation                                                                |
| `rawResponse`                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                       | :heavy_check_mark:                                                                                          | Raw HTTP response; suitable for custom response parsing                                                     |
| `customRoleServiceSimulateResponse`                                                                         | [shared.CustomRoleServiceSimulateResponse](../../../sdk/models/shared/customroleservicesimulateresponse.md) | :heavy_minus_sign:                                                                                          | CustomRoleServiceSimulateResponse returns the user's effective actions under the version.                   |