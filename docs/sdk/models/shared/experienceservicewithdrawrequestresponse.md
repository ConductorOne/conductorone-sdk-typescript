# ExperienceServiceWithdrawRequestResponse

The ExperienceServiceWithdrawRequestResponse message returns the accepted withdrawal action or a rejection from the pre-check. Acceptance does not confirm closure: fulfillment work that already started may still complete. Refresh the request to observe its state.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected


## Example Usage

```typescript
import { ExperienceServiceWithdrawRequestResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceWithdrawRequestResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `accepted`                                                                    | [shared.TaskActionAccepted](../../../sdk/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                            | N/A                                                                           |
| `rejected`                                                                    | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                            | N/A                                                                           |