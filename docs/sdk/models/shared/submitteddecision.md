# SubmittedDecision

A submitted decision.

This message contains a oneof named outcome. Only a single field of the following list may be set at a time:
  - pending
  - applied
  - failed


## Example Usage

```typescript
import { SubmittedDecision } from "conductorone-sdk-typescript/sdk/models/shared";

let value: SubmittedDecision = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `applied`                                                                               | [shared.SubmittedApplied](../../../sdk/models/shared/submittedapplied.md)               | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `choice`                                                                                | [shared.SubmittedDecisionChoice](../../../sdk/models/shared/submitteddecisionchoice.md) | :heavy_minus_sign:                                                                      | The decision.                                                                           |
| `failed`                                                                                | [shared.SubmittedFailed](../../../sdk/models/shared/submittedfailed.md)                 | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `pending`                                                                               | [shared.SubmittedPending](../../../sdk/models/shared/submittedpending.md)               | :heavy_minus_sign:                                                                      | N/A                                                                                     |