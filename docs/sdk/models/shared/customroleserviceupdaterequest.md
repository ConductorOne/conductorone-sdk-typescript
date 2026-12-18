# CustomRoleServiceUpdateRequest

CustomRoleServiceUpdateRequest edits the draft.

## Example Usage

```typescript
import { CustomRoleServiceUpdateRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceUpdateRequest = {};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `base`                                                                                                       | [shared.CustomRoleVersionSelector](../../../sdk/models/shared/customroleversionselector.md)                  | :heavy_minus_sign:                                                                                           | N/A                                                                                                          |
| `definition`                                                                                                 | [shared.CustomRoleDefinition](../../../sdk/models/shared/customroledefinition.md)                            | :heavy_minus_sign:                                                                                           | N/A                                                                                                          |
| `expectedRevision`                                                                                           | *string*                                                                                                     | :heavy_minus_sign:                                                                                           | The head revision the caller read. When set, the update fails with Aborted if the custom role changed since. |