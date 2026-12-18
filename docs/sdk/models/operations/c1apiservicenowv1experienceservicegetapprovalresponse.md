# C1ApiServicenowV1ExperienceServiceGetApprovalResponse

## Example Usage

```typescript
import { C1ApiServicenowV1ExperienceServiceGetApprovalResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiServicenowV1ExperienceServiceGetApprovalResponse = {
  contentType: "<value>",
  statusCode: 53010,
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                     | *string*                                                                                                          | :heavy_check_mark:                                                                                                | HTTP response content type for this operation                                                                     |
| `statusCode`                                                                                                      | *number*                                                                                                          | :heavy_check_mark:                                                                                                | HTTP response status code for this operation                                                                      |
| `rawResponse`                                                                                                     | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                             | :heavy_check_mark:                                                                                                | Raw HTTP response; suitable for custom response parsing                                                           |
| `experienceServiceGetApprovalResponse`                                                                            | [shared.ExperienceServiceGetApprovalResponse](../../../sdk/models/shared/experienceservicegetapprovalresponse.md) | :heavy_minus_sign:                                                                                                | The ExperienceServiceGetApprovalResponse message returns the approval.                                            |