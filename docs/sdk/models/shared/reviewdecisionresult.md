# ReviewDecisionResult

The result of saving or discarding one pending review decision, read back after the write. Concurrent changes can make it stale.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - saved
  - discarded
  - conflict
  - rejected


## Example Usage

```typescript
import { ReviewDecisionResult } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewDecisionResult = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `conflict`                                                                              | [shared.ReviewDecisionConflict](../../../sdk/models/shared/reviewdecisionconflict.md)   | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `discarded`                                                                             | [shared.ReviewDecisionDiscarded](../../../sdk/models/shared/reviewdecisiondiscarded.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `itemId`                                                                                | *string*                                                                                | :heavy_minus_sign:                                                                      | The review item ID from the input.                                                      |
| `rejected`                                                                              | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)                 | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `saved`                                                                                 | [shared.SavedDecision](../../../sdk/models/shared/saveddecision.md)                     | :heavy_minus_sign:                                                                      | N/A                                                                                     |