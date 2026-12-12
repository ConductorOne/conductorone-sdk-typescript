# ReorderFindingRoutingRulesRequest

The ReorderFindingRoutingRulesRequest message.

## Example Usage

```typescript
import { ReorderFindingRoutingRulesRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReorderFindingRoutingRulesRequest = {};
```

## Fields

| Field                                                                                                                                           | Type                                                                                                                                            | Required                                                                                                                                        | Description                                                                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `ruleIds`                                                                                                                                       | *string*[]                                                                                                                                      | :heavy_minus_sign:                                                                                                                              | The ID of every routing rule in the tenant, in the order the rules should<br/> run. The first ID gets priority 1, the second priority 2, and so on. |