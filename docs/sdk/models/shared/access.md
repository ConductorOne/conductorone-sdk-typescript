# Access

Access that can be requested, granted or reviewed: an entitlement, a role within a scope, or an access profile.

This message contains a oneof named access. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile


## Example Usage

```typescript
import { Access } from "conductorone-sdk-typescript/sdk/models/shared";

let value: Access = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `accessProfile`                                                                 | [shared.AccessProfileAccess](../../../sdk/models/shared/accessprofileaccess.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `entitlement`                                                                   | [shared.EntitlementAccess](../../../sdk/models/shared/entitlementaccess.md)     | :heavy_minus_sign:                                                              | N/A                                                                             |
| `scopeRole`                                                                     | [shared.ScopeRoleAccess](../../../sdk/models/shared/scoperoleaccess.md)         | :heavy_minus_sign:                                                              | N/A                                                                             |