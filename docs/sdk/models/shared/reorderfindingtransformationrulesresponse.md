# ReorderFindingTransformationRulesResponse

The ReorderFindingTransformationRulesResponse message.

## Example Usage

```typescript
import { ReorderFindingTransformationRulesResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReorderFindingTransformationRulesResponse = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `list`                                                                                        | [shared.FindingTransformationRule](../../../sdk/models/shared/findingtransformationrule.md)[] | :heavy_minus_sign:                                                                            | The transformation rules in their new order, with evaluation orders 1 to N.                   |