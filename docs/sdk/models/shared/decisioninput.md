# DecisionInput

A decision to save.

## Example Usage

```typescript
import { DecisionInput } from "conductorone-sdk-typescript/sdk/models/shared";

let value: DecisionInput = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `choice`                                                                               | [shared.DecisionInputChoice](../../../sdk/models/shared/decisioninputchoice.md)        | :heavy_minus_sign:                                                                     | The decision.                                                                          |
| `itemId`                                                                               | *string*                                                                               | :heavy_minus_sign:                                                                     | The review item ID.                                                                    |
| `reason`                                                                               | *string*                                                                               | :heavy_minus_sign:                                                                     | The reason. Required when the item's current step requires a reason for this decision. |