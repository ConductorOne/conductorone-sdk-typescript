# ExperienceServiceCreateAccessRequestResponse

The ExperienceServiceCreateAccessRequestResponse message returns the known creation result. A request ID confirms a task exists, not that access was granted.
 Other submission failures are returned as errors, unchanged from ConductorOne.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - created
  - rejected
  - profileAccepted


## Example Usage

```typescript
import { ExperienceServiceCreateAccessRequestResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceCreateAccessRequestResponse = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `created`                                                                                         | [shared.AccessRequestCreated](../../../sdk/models/shared/accessrequestcreated.md)                 | :heavy_minus_sign:                                                                                | N/A                                                                                               |
| `profileAccepted`                                                                                 | [shared.AccessProfileRequestAccepted](../../../sdk/models/shared/accessprofilerequestaccepted.md) | :heavy_minus_sign:                                                                                | N/A                                                                                               |
| `rejected`                                                                                        | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)                           | :heavy_minus_sign:                                                                                | N/A                                                                                               |