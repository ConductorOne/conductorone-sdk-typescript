# C1ApiAppV1AppUserServiceLookupResponse

## Example Usage

```typescript
import { C1ApiAppV1AppUserServiceLookupResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiAppV1AppUserServiceLookupResponse = {
  contentType: "<value>",
  statusCode: 550852,
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                     | *string*                                                                                          | :heavy_check_mark:                                                                                | HTTP response content type for this operation                                                     |
| `statusCode`                                                                                      | *number*                                                                                          | :heavy_check_mark:                                                                                | HTTP response status code for this operation                                                      |
| `rawResponse`                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                             | :heavy_check_mark:                                                                                | Raw HTTP response; suitable for custom response parsing                                           |
| `appUserServiceLookupResponse`                                                                    | [shared.AppUserServiceLookupResponse](../../../sdk/models/shared/appuserservicelookupresponse.md) | :heavy_minus_sign:                                                                                | The accounts that matched a lookup, ordered by account ID.                                        |