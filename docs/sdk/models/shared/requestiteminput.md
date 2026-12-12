# RequestItemInput

One item in a submission. ConductorOne resolves the item's policy and request form on submission and rejects input they do not allow with an error.

This message contains a oneof named target. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile


This message contains a oneof named length. Only a single field of the following list may be set at a time:
  - duration
  - untilRevoked


## Example Usage

```typescript
import { RequestItemInput } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestItemInput = {};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `accessProfile`                                                                                                                        | [shared.AccessProfileTarget](../../../sdk/models/shared/accessprofiletarget.md)                                                        | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |
| `duration`                                                                                                                             | *string*                                                                                                                               | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |
| `emergency`                                                                                                                            | *boolean*                                                                                                                              | :heavy_minus_sign:                                                                                                                     | Request emergency access. Entitlement and scoped-role requests only; ConductorOne uses emergency access only when the item enables it. |
| `entitlement`                                                                                                                          | [shared.EntitlementTarget](../../../sdk/models/shared/entitlementtarget.md)                                                            | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |
| `justification`                                                                                                                        | *string*                                                                                                                               | :heavy_minus_sign:                                                                                                                     | Why the access is needed.                                                                                                              |
| `scopeRole`                                                                                                                            | [shared.ScopeRoleTarget](../../../sdk/models/shared/scoperoletarget.md)                                                                | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |
| `untilRevoked`                                                                                                                         | [shared.UntilRevoked](../../../sdk/models/shared/untilrevoked.md)                                                                      | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |
| `values`                                                                                                                               | Record<string, *any*>                                                                                                                  | :heavy_minus_sign:                                                                                                                     | N/A                                                                                                                                    |