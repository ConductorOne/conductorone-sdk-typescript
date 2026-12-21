# TaskAuditAccountCreated

TaskAuditAccountCreated records an account that was created in the app to complete a
 grant because the requester had no account there.

## Example Usage

```typescript
import { TaskAuditAccountCreated } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TaskAuditAccountCreated = {};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `appId`                                       | *string*                                      | :heavy_minus_sign:                            | The ID of the app the account was created in. |
| `appUserId`                                   | *string*                                      | :heavy_minus_sign:                            | The ID of the created account.                |
| `displayName`                                 | *string*                                      | :heavy_minus_sign:                            | The display name of the created account.      |
| `email`                                       | *string*                                      | :heavy_minus_sign:                            | The email address of the created account.     |