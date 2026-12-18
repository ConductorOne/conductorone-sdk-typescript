# UserRecoveryCodeDetails

UserRecoveryCodeDetails holds non-secret count metadata for a recovery code set.

## Example Usage

```typescript
import { UserRecoveryCodeDetails } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserRecoveryCodeDetails = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `remainingCount`                                                        | *number*                                                                | :heavy_minus_sign:                                                      | Number of unused recovery codes remaining in the set. Read-only.        |
| `totalCount`                                                            | *number*                                                                | :heavy_minus_sign:                                                      | Total number of recovery codes originally issued in the set. Read-only. |