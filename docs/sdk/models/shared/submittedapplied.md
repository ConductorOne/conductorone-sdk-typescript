# SubmittedApplied

A submitted decision that was applied.

## Example Usage

```typescript
import { SubmittedApplied } from "conductorone-sdk-typescript/sdk/models/shared";

let value: SubmittedApplied = {};
```

## Fields

| Field                                                                                                                                      | Type                                                                                                                                       | Required                                                                                                                                   | Description                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `revokeRequestId`                                                                                                                          | *string*                                                                                                                                   | :heavy_minus_sign:                                                                                                                         | For a revoke decision, the ID of the revocation request it created, when the caller may see it. Access stays until that request completes. |