# ScopeRoleAccess

A role within a scope.

## Example Usage

```typescript
import { ScopeRoleAccess } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ScopeRoleAccess = {};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `app`                                                               | [shared.ServiceNowApp](../../../sdk/models/shared/servicenowapp.md) | :heavy_minus_sign:                                                  | N/A                                                                 |
| `ref`                                                               | [shared.ScopeRoleRef](../../../sdk/models/shared/scoperoleref.md)   | :heavy_minus_sign:                                                  | N/A                                                                 |
| `roleDisplayName`                                                   | *string*                                                            | :heavy_minus_sign:                                                  | The role's display name.                                            |
| `scopeDisplayName`                                                  | *string*                                                            | :heavy_minus_sign:                                                  | The scope's display name.                                           |