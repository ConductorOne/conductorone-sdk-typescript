# C1ApiLocalDirectoryV1LocalDirectoryMemberServiceEnableResponse

## Example Usage

```typescript
import { C1ApiLocalDirectoryV1LocalDirectoryMemberServiceEnableResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiLocalDirectoryV1LocalDirectoryMemberServiceEnableResponse = {
  contentType: "<value>",
  statusCode: 935585,
};
```

## Fields

| Field                                                                                                                       | Type                                                                                                                        | Required                                                                                                                    | Description                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                               | *string*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response content type for this operation                                                                               |
| `statusCode`                                                                                                                | *number*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response status code for this operation                                                                                |
| `rawResponse`                                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                       | :heavy_check_mark:                                                                                                          | Raw HTTP response; suitable for custom response parsing                                                                     |
| `localDirectoryMemberServiceEnableResponse`                                                                                 | [shared.LocalDirectoryMemberServiceEnableResponse](../../../sdk/models/shared/localdirectorymemberserviceenableresponse.md) | :heavy_minus_sign:                                                                                                          | LocalDirectoryMemberServiceEnableResponse returns the updated local directory member.                                       |