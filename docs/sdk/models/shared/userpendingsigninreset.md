# UserPendingSignInReset

UserPendingSignInReset summarizes an active administrator-initiated sign-in reset awaiting completion.

## Example Usage

```typescript
import { UserPendingSignInReset } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserPendingSignInReset = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `initiatedByUserId`                                                                           | *string*                                                                                      | :heavy_minus_sign:                                                                            | Identifier of the administrator who initiated the sign-in reset, if recorded. Read-only.      |