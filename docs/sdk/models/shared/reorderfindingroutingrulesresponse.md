# ReorderFindingRoutingRulesResponse

The ReorderFindingRoutingRulesResponse message.

## Example Usage

```typescript
import { ReorderFindingRoutingRulesResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReorderFindingRoutingRulesResponse = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `list`                                                                          | [shared.FindingRoutingRule](../../../sdk/models/shared/findingroutingrule.md)[] | :heavy_minus_sign:                                                              | The routing rules in their new order, with priorities 1 to N.                   |