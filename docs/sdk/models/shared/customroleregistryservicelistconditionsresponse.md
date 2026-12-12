# CustomRoleRegistryServiceListConditionsResponse

CustomRoleRegistryServiceListConditionsResponse returns every matching condition.

## Example Usage

```typescript
import { CustomRoleRegistryServiceListConditionsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleRegistryServiceListConditionsResponse = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `conditionRegistryVersion`                                                              | *number*                                                                                | :heavy_minus_sign:                                                                      | The current condition registry version.                                                 |
| `list`                                                                                  | [shared.ConditionRegistryEntry](../../../sdk/models/shared/conditionregistryentry.md)[] | :heavy_minus_sign:                                                                      | The conditions, ordered by name.                                                        |