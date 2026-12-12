# C1ApiServicenowV1ExperienceServiceListReviewItemsResponse

## Example Usage

```typescript
import { C1ApiServicenowV1ExperienceServiceListReviewItemsResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiServicenowV1ExperienceServiceListReviewItemsResponse = {
  contentType: "<value>",
  statusCode: 174852,
};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                             | *string*                                                                                                                  | :heavy_check_mark:                                                                                                        | HTTP response content type for this operation                                                                             |
| `statusCode`                                                                                                              | *number*                                                                                                                  | :heavy_check_mark:                                                                                                        | HTTP response status code for this operation                                                                              |
| `rawResponse`                                                                                                             | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                                     | :heavy_check_mark:                                                                                                        | Raw HTTP response; suitable for custom response parsing                                                                   |
| `experienceServiceListReviewItemsResponse`                                                                                | [shared.ExperienceServiceListReviewItemsResponse](../../../sdk/models/shared/experienceservicelistreviewitemsresponse.md) | :heavy_minus_sign:                                                                                                        | The ExperienceServiceListReviewItemsResponse message returns one page of review items.                                    |