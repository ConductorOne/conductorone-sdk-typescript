# ReviewDecisionConflict

A decision could not be edited because the review item changed.

## Example Usage

```typescript
import { ReviewDecisionConflict } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReviewDecisionConflict = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `reason`                                                                                          | [shared.ReviewDecisionConflictReason](../../../sdk/models/shared/reviewdecisionconflictreason.md) | :heavy_minus_sign:                                                                                | Why the item conflicted.                                                                          |