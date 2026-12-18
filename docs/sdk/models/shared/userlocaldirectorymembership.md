# UserLocalDirectoryMembership

UserLocalDirectoryMembership links a user to one of their non-deleted local directory memberships.

## Example Usage

```typescript
import { UserLocalDirectoryMembership } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserLocalDirectoryMembership = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `appId`                                                                                | *string*                                                                               | :heavy_minus_sign:                                                                     | Application identifier of the local directory. Read-only.                              |
| `appUserId`                                                                            | *string*                                                                               | :heavy_minus_sign:                                                                     | App user identifier of the user's membership in this local directory. Read-only.       |
| `displayName`                                                                          | *string*                                                                               | :heavy_minus_sign:                                                                     | Human-readable name of the local directory. Read-only.                                 |
| `enabled`                                                                              | *boolean*                                                                              | :heavy_minus_sign:                                                                     | Whether the user's membership in this local directory is currently enabled. Read-only. |