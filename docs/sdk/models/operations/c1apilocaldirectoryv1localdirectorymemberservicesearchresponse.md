# C1ApiLocalDirectoryV1LocalDirectoryMemberServiceSearchResponse

## Example Usage

```typescript
import { C1ApiLocalDirectoryV1LocalDirectoryMemberServiceSearchResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiLocalDirectoryV1LocalDirectoryMemberServiceSearchResponse = {
  contentType: "<value>",
  statusCode: 667108,
};
```

## Fields

| Field                                                                                                                       | Type                                                                                                                        | Required                                                                                                                    | Description                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                               | *string*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response content type for this operation                                                                               |
| `statusCode`                                                                                                                | *number*                                                                                                                    | :heavy_check_mark:                                                                                                          | HTTP response status code for this operation                                                                                |
| `rawResponse`                                                                                                               | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                       | :heavy_check_mark:                                                                                                          | Raw HTTP response; suitable for custom response parsing                                                                     |
| `localDirectoryMemberServiceSearchResponse`                                                                                 | [shared.LocalDirectoryMemberServiceSearchResponse](../../../sdk/models/shared/localdirectorymemberservicesearchresponse.md) | :heavy_minus_sign:                                                                                                          | LocalDirectoryMemberServiceSearchResponse returns a page of local directory members.                                        |