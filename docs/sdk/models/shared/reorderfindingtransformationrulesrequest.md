# ReorderFindingTransformationRulesRequest

The ReorderFindingTransformationRulesRequest message.

## Example Usage

```typescript
import { ReorderFindingTransformationRulesRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ReorderFindingTransformationRulesRequest = {};
```

## Fields

| Field                                                                                                                                                 | Type                                                                                                                                                  | Required                                                                                                                                              | Description                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ruleIds`                                                                                                                                             | *string*[]                                                                                                                                            | :heavy_minus_sign:                                                                                                                                    | The ID of every transformation rule in the tenant, in the order the rules<br/> should run. The first ID gets evaluation order 1, the second 2, and so on. |