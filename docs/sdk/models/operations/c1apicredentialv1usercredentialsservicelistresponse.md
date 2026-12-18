# C1ApiCredentialV1UserCredentialsServiceListResponse

## Example Usage

```typescript
import { C1ApiCredentialV1UserCredentialsServiceListResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCredentialV1UserCredentialsServiceListResponse = {
  contentType: "<value>",
  statusCode: 53901,
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                     | *string*                                                                                                          | :heavy_check_mark:                                                                                                | HTTP response content type for this operation                                                                     |
| `statusCode`                                                                                                      | *number*                                                                                                          | :heavy_check_mark:                                                                                                | HTTP response status code for this operation                                                                      |
| `rawResponse`                                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                             | :heavy_check_mark:                                                                                                | Raw HTTP response; suitable for custom response parsing                                                           |
| `userCredentialsServiceListResponse`                                                                              | [shared.UserCredentialsServiceListResponse](../../../sdk/models/shared/usercredentialsservicelistresponse.md)     | :heavy_minus_sign:                                                                                                | UserCredentialsServiceListResponse returns non-secret credential metadata and policy context for the target user. |