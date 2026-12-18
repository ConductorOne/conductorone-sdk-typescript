# C1ApiLocalDirectoryV1LocalDirectoryMemberServiceResetSignInResponse

## Example Usage

```typescript
import { C1ApiLocalDirectoryV1LocalDirectoryMemberServiceResetSignInResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiLocalDirectoryV1LocalDirectoryMemberServiceResetSignInResponse =
  {
    contentType: "<value>",
    statusCode: 354127,
  };
```

## Fields

| Field                                                                                                                                 | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                                         | *string*                                                                                                                              | :heavy_check_mark:                                                                                                                    | HTTP response content type for this operation                                                                                         |
| `statusCode`                                                                                                                          | *number*                                                                                                                              | :heavy_check_mark:                                                                                                                    | HTTP response status code for this operation                                                                                          |
| `rawResponse`                                                                                                                         | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                                 | :heavy_check_mark:                                                                                                                    | Raw HTTP response; suitable for custom response parsing                                                                               |
| `localDirectoryMemberServiceResetSignInResponse`                                                                                      | [shared.LocalDirectoryMemberServiceResetSignInResponse](../../../sdk/models/shared/localdirectorymemberserviceresetsigninresponse.md) | :heavy_minus_sign:                                                                                                                    | LocalDirectoryMemberServiceResetSignInResponse returns the one-time setup link generated for the reset member.                        |