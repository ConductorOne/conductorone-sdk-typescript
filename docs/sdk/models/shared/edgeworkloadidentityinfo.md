# EdgeWorkloadIdentityInfo

The EdgeWorkloadIdentityInfo message.

## Example Usage

```typescript
import { EdgeWorkloadIdentityInfo } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeWorkloadIdentityInfo = {};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `issuerUrl`                           | *string*                              | :heavy_minus_sign:                    | OIDC issuer URL for this tenant.      |
| `jwksUrl`                             | *string*                              | :heavy_minus_sign:                    | URL of the issuer's JSON Web Key Set. |
| `subject`                             | *string*                              | :heavy_minus_sign:                    | Stable OIDC subject for this Edge.    |