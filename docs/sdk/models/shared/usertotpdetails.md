# UserTotpDetails

UserTotpDetails holds non-secret administrative metadata for an authenticator app (TOTP) credential.

## Example Usage

```typescript
import { UserTotpDetails } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserTotpDetails = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `digits`                                                                           | *number*                                                                           | :heavy_minus_sign:                                                                 | Number of digits in each generated one-time code. Read-only.                       |
| `periodSeconds`                                                                    | *number*                                                                           | :heavy_minus_sign:                                                                 | Time period in seconds for which each generated one-time code is valid. Read-only. |