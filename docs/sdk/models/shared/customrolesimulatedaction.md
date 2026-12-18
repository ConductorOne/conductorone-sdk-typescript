# CustomRoleSimulatedAction

SimulatedAction is one action the simulated user would hold.

## Example Usage

```typescript
import { CustomRoleSimulatedAction } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleSimulatedAction = {};
```

## Fields

| Field                                                                                                                          | Type                                                                                                                           | Required                                                                                                                       | Description                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `actionId`                                                                                                                     | *string*                                                                                                                       | :heavy_minus_sign:                                                                                                             | The action ID.                                                                                                                 |
| `allowedAtGate`                                                                                                                | *boolean*                                                                                                                      | :heavy_minus_sign:                                                                                                             | Whether the user would hold every permission of the action at the gate.                                                        |
| `conditional`                                                                                                                  | *boolean*                                                                                                                      | :heavy_minus_sign:                                                                                                             | Whether the grant depends on a per-object condition.                                                                           |
| `ruleId`                                                                                                                       | *string*                                                                                                                       | :heavy_minus_sign:                                                                                                             | The id of the granting rule. rule_index is positional in the simulated definition; rule_id is the<br/> stable anchor across edits. |
| `ruleIndex`                                                                                                                    | *number*                                                                                                                       | :heavy_minus_sign:                                                                                                             | The rule that grants the action.                                                                                               |