# CustomRoleRegistryServiceGetJsonSchemaResponse

CustomRoleRegistryServiceGetJsonSchemaResponse returns the JSON Schema.

## Example Usage

```typescript
import { CustomRoleRegistryServiceGetJsonSchemaResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleRegistryServiceGetJsonSchemaResponse = {};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `jsonSchema`                                                             | *string*                                                                 | :heavy_minus_sign:                                                       | The draft 2020-12 JSON Schema for the current definition schema version. |
| `schemaVersion`                                                          | *number*                                                                 | :heavy_minus_sign:                                                       | The definition schema version the JSON Schema describes.                 |