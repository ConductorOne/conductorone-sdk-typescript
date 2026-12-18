# ScopeRoleRef

Identifies a (scope, role) pair on an IaaS/sparse-ACL app. The app ID may be
 omitted when the enclosing request already supplies it; handlers validate
 consistency.

## Example Usage

```typescript
import { ScopeRoleRef } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ScopeRoleRef = {};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `appId`                                                                           | *string*                                                                          | :heavy_minus_sign:                                                                | The app the (scope, role) pair lives on.                                          |
| `roleResourceId`                                                                  | *string*                                                                          | :heavy_minus_sign:                                                                | The resource ID and resource type ID of the role (what permission is granted).    |
| `roleResourceTypeId`                                                              | *string*                                                                          | :heavy_minus_sign:                                                                | The roleResourceTypeId field.                                                     |
| `scopeResourceId`                                                                 | *string*                                                                          | :heavy_minus_sign:                                                                | The resource ID and resource type ID of the scope (where the permission applies). |
| `scopeResourceTypeId`                                                             | *string*                                                                          | :heavy_minus_sign:                                                                | The scopeResourceTypeId field.                                                    |