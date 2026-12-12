# CustomRoleVersionSelector

CustomRoleVersionSelector picks one version. Set at most one field; when neither is set, the latest version is used.

## Example Usage

```typescript
import { CustomRoleVersionSelector } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleVersionSelector = {};
```

## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `pointer`                                               | [shared.Pointer](../../../sdk/models/shared/pointer.md) | :heavy_minus_sign:                                      | A pointer on the custom role.                           |
| `version`                                               | *number*                                                | :heavy_minus_sign:                                      | An exact version number.                                |