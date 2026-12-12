# ExperienceServiceSubmitRequestInformationResponse

The ExperienceServiceSubmitRequestInformationResponse message returns the accepted task action or a rejection from the pre-check. Other failures, including invalid values, are returned as errors. Refresh the request to observe the next policy step.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected


## Example Usage

```typescript
import { ExperienceServiceSubmitRequestInformationResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSubmitRequestInformationResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `accepted`                                                                    | [shared.TaskActionAccepted](../../../sdk/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                            | N/A                                                                           |
| `rejected`                                                                    | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                            | N/A                                                                           |