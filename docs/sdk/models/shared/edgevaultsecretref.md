# EdgeVaultSecretRef

EdgeVaultSecretRef identifies a version-pinned secret in Tenant Vault.

## Example Usage

```typescript
import { EdgeVaultSecretRef } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeVaultSecretRef = {};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `contentType`                                  | *string*                                       | :heavy_minus_sign:                             | Secret content type. Must be api_key.          |
| `expectedSecretVersion`                        | *string*                                       | :heavy_minus_sign:                             | Active secret version required by this header. |
| `secretId`                                     | *string*                                       | :heavy_minus_sign:                             | Secret to read.                                |
| `vaultBoundaryId`                              | *string*                                       | :heavy_minus_sign:                             | Vault containing the secret.                   |