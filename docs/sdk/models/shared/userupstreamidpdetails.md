# UserUpstreamIdpDetails

UserUpstreamIdpDetails holds non-secret administrative metadata for an external or delegated identity provider credential.

## Example Usage

```typescript
import { UserUpstreamIdpDetails } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserUpstreamIdpDetails = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `authConfigDisplayName`                                                                           | *string*                                                                                          | :heavy_minus_sign:                                                                                | Human-readable name of the tenant authentication configuration, when available. Read-only.        |
| `authConfigId`                                                                                    | *string*                                                                                          | :heavy_minus_sign:                                                                                | Identifier of the tenant authentication configuration associated with this credential. Read-only. |