# FactWrite

FactWrite declares one fact an action changes.

## Example Usage

```typescript
import { FactWrite } from "conductorone-sdk-typescript/sdk/models/shared";

let value: FactWrite = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `fact`                                                | *string*                                              | :heavy_minus_sign:                                    | Fact name.                                            |
| `op`                                                  | [shared.Op](../../../sdk/models/shared/op.md)         | :heavy_minus_sign:                                    | How the action changes the fact.                      |
| `resourceType`                                        | *string*                                              | :heavy_minus_sign:                                    | Resource type the fact belongs to.                    |
| `target`                                              | [shared.Target](../../../sdk/models/shared/target.md) | :heavy_minus_sign:                                    | Whose fact the action changes.                        |