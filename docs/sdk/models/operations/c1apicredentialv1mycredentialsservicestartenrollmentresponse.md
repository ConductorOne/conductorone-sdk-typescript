# C1ApiCredentialV1MyCredentialsServiceStartEnrollmentResponse

## Example Usage

```typescript
import { C1ApiCredentialV1MyCredentialsServiceStartEnrollmentResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCredentialV1MyCredentialsServiceStartEnrollmentResponse = {
  contentType: "<value>",
  statusCode: 624684,
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                   | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | HTTP response content type for this operation                                                                                   |
| `statusCode`                                                                                                                    | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | HTTP response status code for this operation                                                                                    |
| `rawResponse`                                                                                                                   | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                           | :heavy_check_mark:                                                                                                              | Raw HTTP response; suitable for custom response parsing                                                                         |
| `myCredentialsServiceStartEnrollmentResponse`                                                                                   | [shared.MyCredentialsServiceStartEnrollmentResponse](../../../sdk/models/shared/mycredentialsservicestartenrollmentresponse.md) | :heavy_minus_sign:                                                                                                              | MyCredentialsServiceStartEnrollmentResponse returns the ceremony identifier and enrollment challenge.                           |