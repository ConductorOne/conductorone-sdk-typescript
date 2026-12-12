# C1ApiServicenowV1ExperienceServiceGetContextResponse

## Example Usage

```typescript
import { C1ApiServicenowV1ExperienceServiceGetContextResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiServicenowV1ExperienceServiceGetContextResponse = {
  contentType: "<value>",
  statusCode: 768925,
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                   | *string*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response content type for this operation                                                                   |
| `statusCode`                                                                                                    | *number*                                                                                                        | :heavy_check_mark:                                                                                              | HTTP response status code for this operation                                                                    |
| `rawResponse`                                                                                                   | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                           | :heavy_check_mark:                                                                                              | Raw HTTP response; suitable for custom response parsing                                                         |
| `experienceServiceGetContextResponse`                                                                           | [shared.ExperienceServiceGetContextResponse](../../../sdk/models/shared/experienceservicegetcontextresponse.md) | :heavy_minus_sign:                                                                                              | The ExperienceServiceGetContextResponse message returns the caller's identity and capabilities.                 |