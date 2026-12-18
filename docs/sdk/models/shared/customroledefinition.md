# CustomRoleDefinition

CustomRoleDefinition is the authored custom role, schema version 1. Its JSON form is the
 definition validated by the published JSON Schema.

## Example Usage

```typescript
import { CustomRoleDefinition } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleDefinition = {};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `description`                                                                | *string*                                                                     | :heavy_minus_sign:                                                           | The description of the role.                                                 |
| `displayName`                                                                | *string*                                                                     | :heavy_minus_sign:                                                           | The display name of the role.                                                |
| `id`                                                                         | *string*                                                                     | :heavy_minus_sign:                                                           | The server-assigned custom role ID. Empty on create.                         |
| `rules`                                                                      | [shared.CustomRoleRule](../../../sdk/models/shared/customrolerule.md)[]      | :heavy_minus_sign:                                                           | The rules of the role. Rules combine with OR; at least one rule is required. |
| `schemaVersion`                                                              | *number*                                                                     | :heavy_minus_sign:                                                           | Schema version of the definition. Only 1 is accepted.                        |