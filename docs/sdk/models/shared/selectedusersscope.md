# SelectedUsersScope

The SelectedUsersScope message.

## Example Usage

```typescript
import { SelectedUsersScope } from "conductorone-sdk-typescript/sdk/models/shared";

let value: SelectedUsersScope = {};
```

## Fields

| Field                                                                                                                                                               | Type                                                                                                                                                                | Required                                                                                                                                                            | Description                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `userIds`                                                                                                                                                           | *string*[]                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                  | The users in scope. Accepts at most 200 user IDs; requests with more are rejected.<br/> To scope to a larger population, use user criteria or a CEL expression instead. |