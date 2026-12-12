# ExperienceServiceDecideApprovalRequest

The ExperienceServiceDecideApprovalRequest message approves or denies the current step.

## Example Usage

```typescript
import { ExperienceServiceDecideApprovalRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceDecideApprovalRequest = {};
```

## Fields

| Field                                                                                                                                 | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `approvalId`                                                                                                                          | *string*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | The approval ID.                                                                                                                      |
| `comment`                                                                                                                             | *string*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | The approval comment, at most 1024 bytes. Required when the policy requires one for this decision.                                    |
| `decision`                                                                                                                            | [shared.ExperienceServiceDecideApprovalRequestDecision](../../../sdk/models/shared/experienceservicedecideapprovalrequestdecision.md) | :heavy_minus_sign:                                                                                                                    | The decision.                                                                                                                         |
| `stepId`                                                                                                                              | *string*                                                                                                                              | :heavy_minus_sign:                                                                                                                    | The step ID the caller reviewed. If it is no longer current, the decision is rejected with reason stale.                              |