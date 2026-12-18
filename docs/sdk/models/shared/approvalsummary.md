# ApprovalSummary

An approval in a list.

This message contains a oneof named status. Only a single field of the following list may be set at a time:
  - awaiting
  - awaitingOthers
  - decided
  - reassigned


This message contains a oneof named details. Only a single field of the following list may be set at a time:
  - visible


## Example Usage

```typescript
import { ApprovalSummary } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalSummary = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `awaiting`                                                                                    | [shared.ApprovalAwaiting](../../../sdk/models/shared/approvalawaiting.md)                     | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `awaitingOthers`                                                                              | [shared.ApprovalAwaitingOthers](../../../sdk/models/shared/approvalawaitingothers.md)         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `decided`                                                                                     | [shared.ApprovalDecided](../../../sdk/models/shared/approvaldecided.md)                       | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `dueAt`                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | The approval ID.                                                                              |
| `reassigned`                                                                                  | [shared.ApprovalReassigned](../../../sdk/models/shared/approvalreassigned.md)                 | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `stepKind`                                                                                    | [shared.StepKind](../../../sdk/models/shared/stepkind.md)                                     | :heavy_minus_sign:                                                                            | The kind of step.                                                                             |
| `visible`                                                                                     | [shared.ApprovalDetails](../../../sdk/models/shared/approvaldetails.md)                       | :heavy_minus_sign:                                                                            | N/A                                                                                           |