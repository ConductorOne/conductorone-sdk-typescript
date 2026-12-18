# CustomRoleServiceValidateRequest

CustomRoleServiceValidateRequest checks the draft or an unsaved definition. It writes nothing.

This message contains a oneof named target. Only a single field of the following list may be set at a time:
  - version
  - definition


## Example Usage

```typescript
import { CustomRoleServiceValidateRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceValidateRequest = {};
```

## Fields

| Field                                                                                                                                                                      | Type                                                                                                                                                                       | Required                                                                                                                                                                   | Description                                                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `definition`                                                                                                                                                               | [shared.CustomRoleDefinition](../../../sdk/models/shared/customroledefinition.md)                                                                                          | :heavy_minus_sign:                                                                                                                                                         | N/A                                                                                                                                                                        |
| `expectedRevision`                                                                                                                                                         | *string*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                         | The head revision the caller read. When set, validation fails with Aborted if the custom role changed since.                                                               |
| `version`                                                                                                                                                                  | *number*                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                         | The saved version to check.<br/>This field is part of the `target` oneof.<br/>See the documentation for `c1.api.custom_role.v1.CustomRoleServiceValidateRequest` for more details. |