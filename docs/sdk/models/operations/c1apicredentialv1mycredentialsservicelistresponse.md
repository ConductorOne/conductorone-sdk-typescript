# C1ApiCredentialV1MyCredentialsServiceListResponse

## Example Usage

```typescript
import { C1ApiCredentialV1MyCredentialsServiceListResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiCredentialV1MyCredentialsServiceListResponse = {
  contentType: "<value>",
  statusCode: 991800,
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                   | *string*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response content type for this operation                                                                   |
| `statusCode`                                                                                                    | *number*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response status code for this operation                                                                    |
| `rawResponse`                                                                                                   | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                           | :heavy_check_mark:                                                                                              | Raw HTTP response; suitable for custom response parsing                                                         |
| `myCredentialsServiceListResponse`                                                                              | [shared.MyCredentialsServiceListResponse](../../../sdk/models/shared/mycredentialsservicelistresponse.md)       | :heavy_minus_sign:                                                                                              | MyCredentialsServiceListResponse returns the authenticated user's credentials and self-management capabilities. |