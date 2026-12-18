# LocalDirectoryMemberServiceResetSignInResponse

LocalDirectoryMemberServiceResetSignInResponse returns the one-time setup link generated for the reset member.

## Example Usage

```typescript
import { LocalDirectoryMemberServiceResetSignInResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: LocalDirectoryMemberServiceResetSignInResponse = {};
```

## Fields

| Field                                                                                                                                     | Type                                                                                                                                      | Required                                                                                                                                  | Description                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `expiresAt`                                                                                                                               | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                             | :heavy_minus_sign:                                                                                                                        | N/A                                                                                                                                       |
| `resetUrl`                                                                                                                                | *string*                                                                                                                                  | :heavy_minus_sign:                                                                                                                        | One-time setup URL the member opens to enroll new sign-in credentials. Returned only here; ConductorOne stores only a hash of its secret. |
| `setupId`                                                                                                                                 | *string*                                                                                                                                  | :heavy_minus_sign:                                                                                                                        | Unique identifier of the account setup session created for re-enrollment.                                                                 |