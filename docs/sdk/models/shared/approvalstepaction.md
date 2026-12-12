# ApprovalStepAction

What an approval step asks of the caller.

This message contains a oneof named decide. Only a single field of the following list may be set at a time:
  - allowed
  - blocked


## Example Usage

```typescript
import { ApprovalStepAction } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalStepAction = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `allowed`                                                                       | [shared.DecideAllowed](../../../sdk/models/shared/decideallowed.md)             | :heavy_minus_sign:                                                              | N/A                                                                             |
| `approveCommentRequired`                                                        | *boolean*                                                                       | :heavy_minus_sign:                                                              | True when a comment is required to approve.                                     |
| `blocked`                                                                       | [shared.DecideBlocked](../../../sdk/models/shared/decideblocked.md)             | :heavy_minus_sign:                                                              | N/A                                                                             |
| `continueInC1`                                                                  | [shared.ContinueInC1](../../../sdk/models/shared/continueinc1.md)               | :heavy_minus_sign:                                                              | N/A                                                                             |
| `denyCommentRequired`                                                           | *boolean*                                                                       | :heavy_minus_sign:                                                              | True when a comment is required to deny.                                        |
| `verificationRequired`                                                          | *boolean*                                                                       | :heavy_minus_sign:                                                              | True when approving requires identity verification in the ConductorOne web app. |