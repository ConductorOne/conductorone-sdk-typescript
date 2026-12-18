# ScopeRoleTarget

A role within a scope to request.

## Example Usage

```typescript
import { ScopeRoleTarget } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ScopeRoleTarget = {};
```

## Fields

| Field                                                                                                                                                                                | Type                                                                                                                                                                                 | Required                                                                                                                                                                             | Description                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `accountId`                                                                                                                                                                          | *string*                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                   | The account to grant access to. Empty lets ConductorOne choose the person's only account; when the person has several accounts the request is rejected with reason account required. |
| `ref`                                                                                                                                                                                | [shared.ScopeRoleRef](../../../sdk/models/shared/scoperoleref.md)                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                   | N/A                                                                                                                                                                                  |