# C1ApiServicenowV1ExperienceServiceGetRequestResponse

## Example Usage

```typescript
import { C1ApiServicenowV1ExperienceServiceGetRequestResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiServicenowV1ExperienceServiceGetRequestResponse = {
  contentType: "<value>",
  statusCode: 55156,
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                   | *string*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response content type for this operation                                                                   |
| `statusCode`                                                                                                    | *number*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response status code for this operation                                                                    |
| `rawResponse`                                                                                                   | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                           | :heavy_check_mark:                                                                                              | Raw HTTP response; suitable for custom response parsing                                                         |
| `experienceServiceGetRequestResponse`                                                                           | [shared.ExperienceServiceGetRequestResponse](../../../sdk/models/shared/experienceservicegetrequestresponse.md) | :heavy_minus_sign:                                                                                              | The ExperienceServiceGetRequestResponse message returns the request.                                            |