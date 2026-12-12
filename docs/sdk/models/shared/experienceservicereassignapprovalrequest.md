# ExperienceServiceReassignApprovalRequest

The ExperienceServiceReassignApprovalRequest message reassigns the current step.

## Example Usage

```typescript
import { ExperienceServiceReassignApprovalRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceReassignApprovalRequest = {};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `approvalId`                                                                                                 | *string*                                                                                                     | :heavy_minus_sign:                                                                                           | The approval ID.                                                                                             |
| `reason`                                                                                                     | *string*                                                                                                     | :heavy_minus_sign:                                                                                           | Why the step is reassigned, at most 1024 bytes. Required when the policy requires a reason.                  |
| `stepId`                                                                                                     | *string*                                                                                                     | :heavy_minus_sign:                                                                                           | The step ID the caller reviewed. If it is no longer current, the reassignment is rejected with reason stale. |
| `toUserId`                                                                                                   | *string*                                                                                                     | :heavy_minus_sign:                                                                                           | The person to reassign to. Must be a candidate the policy allows.                                            |