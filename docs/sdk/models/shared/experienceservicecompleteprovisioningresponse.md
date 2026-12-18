# ExperienceServiceCompleteProvisioningResponse

The ExperienceServiceCompleteProvisioningResponse message returns the accepted task action or a rejection. Refresh the approval after acceptance; the policy and fulfillment may still be processing. Rejections come from a check of the current request before the outcome is sent; they are advisory. If the request changes before the outcome is applied, the ConductorOne error is returned as an RPC error instead.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected


## Example Usage

```typescript
import { ExperienceServiceCompleteProvisioningResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceCompleteProvisioningResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `accepted`                                                                    | [shared.TaskActionAccepted](../../../sdk/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                            | N/A                                                                           |
| `rejected`                                                                    | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                            | N/A                                                                           |