# SavedDecision

A saved decision that is not yet submitted.

## Example Usage

```typescript
import { SavedDecision } from "conductorone-sdk-typescript/sdk/models/shared";

let value: SavedDecision = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `choice`                                                                        | [shared.SavedDecisionChoice](../../../sdk/models/shared/saveddecisionchoice.md) | :heavy_minus_sign:                                                              | The decision.                                                                   |
| `reason`                                                                        | *string*                                                                        | :heavy_minus_sign:                                                              | The reason, when given.                                                         |