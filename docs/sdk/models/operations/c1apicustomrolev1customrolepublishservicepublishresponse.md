# C1ApiCustomRoleV1CustomRolePublishServicePublishResponse

## Example Usage

```typescript
import { C1ApiCustomRoleV1CustomRolePublishServicePublishResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCustomRoleV1CustomRolePublishServicePublishResponse = {
  contentType: "<value>",
  statusCode: 285790,
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                             | *string*                                                                                                  | :heavy_check_mark:                                                                                        | HTTP response content type for this operation                                                             |
| `statusCode`                                                                                              | *number*                                                                                                  | :heavy_check_mark:                                                                                        | HTTP response status code for this operation                                                              |
| `rawResponse`                                                                                             | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                     | :heavy_check_mark:                                                                                        | Raw HTTP response; suitable for custom response parsing                                                   |
| `customRoleServicePublishResponse`                                                                        | [shared.CustomRoleServicePublishResponse](../../../sdk/models/shared/customroleservicepublishresponse.md) | :heavy_minus_sign:                                                                                        | CustomRoleServicePublishResponse returns the custom role at its published version.                        |