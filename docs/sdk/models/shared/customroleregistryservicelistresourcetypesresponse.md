# CustomRoleRegistryServiceListResourceTypesResponse

CustomRoleRegistryServiceListResourceTypesResponse returns every resource type in the catalog.

## Example Usage

```typescript
import { CustomRoleRegistryServiceListResourceTypesResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleRegistryServiceListResourceTypesResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `catalogVersion`                                                              | *number*                                                                      | :heavy_minus_sign:                                                            | The current action catalog version.                                           |
| `list`                                                                        | [shared.ResourceTypeEntry](../../../sdk/models/shared/resourcetypeentry.md)[] | :heavy_minus_sign:                                                            | The resource types, ordered by resource_type.                                 |