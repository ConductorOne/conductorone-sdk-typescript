# C1ApiCustomRoleV1CustomRoleServiceGetImpactPreviewResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRoleServiceGetImpactPreviewResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRoleServiceGetImpactPreviewResponse = {
  contentType: "<value>",
  statusCode: 732975,
};
```

## Fields

| Field                                                                                                                       | Type                                                                                                                        | Required                                                                                                                    | Description                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                               | *string*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response content type for this operation                                                                               |
| `statusCode`                                                                                                                | *number*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response status code for this operation                                                                                |
| `rawResponse`                                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                       | :heavy_check_mark:                                                                                                          | Raw HTTP response; suitable for custom response parsing                                                                     |
| `customRoleServiceGetImpactPreviewResponse`                                                                                 | [shared.CustomRoleServiceGetImpactPreviewResponse](../../../sdk/models/shared/customroleservicegetimpactpreviewresponse.md) | :heavy_minus_sign:                                                                                                          | CustomRoleServiceGetImpactPreviewResponse returns the preview and one page of deltas.                                       |