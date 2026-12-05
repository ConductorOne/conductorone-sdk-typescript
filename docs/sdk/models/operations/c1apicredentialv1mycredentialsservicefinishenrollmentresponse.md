# C1ApiCredentialV1MyCredentialsServiceFinishEnrollmentResponse

## Example Usage

```typescript
import { C1ApiCredentialV1MyCredentialsServiceFinishEnrollmentResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCredentialV1MyCredentialsServiceFinishEnrollmentResponse = {
  contentType: "<value>",
  statusCode: 607590,
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                     | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | HTTP response content type for this operation                                                                                     |
| `statusCode`                                                                                                                      | *number*                                                                                                                          | :heavy_check_mark:                                                                                                                | HTTP response status code for this operation                                                                                      |
| `rawResponse`                                                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                             | :heavy_check_mark:                                                                                                                | Raw HTTP response; suitable for custom response parsing                                                                           |
| `myCredentialsServiceFinishEnrollmentResponse`                                                                                    | [shared.MyCredentialsServiceFinishEnrollmentResponse](../../../sdk/models/shared/mycredentialsservicefinishenrollmentresponse.md) | :heavy_minus_sign:                                                                                                                | MyCredentialsServiceFinishEnrollmentResponse returns the newly enrolled credential.                                               |