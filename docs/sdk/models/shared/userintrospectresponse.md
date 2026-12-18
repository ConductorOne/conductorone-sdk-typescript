# UserIntrospectResponse

The IntrospectResponse message.

## Example Usage

```typescript
import { UserIntrospectResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UserIntrospectResponse = {};
```

## Fields

| Field                                                                                                                                                               | Type                                                                                                                                                                | Required                                                                                                                                                            | Description                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `expanded`                                                                                                                                                          | [shared.UserIntrospectResponseExpanded](../../../sdk/models/shared/userintrospectresponseexpanded.md)[]                                                             | :heavy_minus_sign:                                                                                                                                                  | The expanded field.                                                                                                                                                 |
| `unconditionalCustomActions`                                                                                                                                        | *string*[]                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                  | Custom role actions the caller holds unconditionally, as resource_type.verb (for example "app.search"). The view action is reported as get (for example "app.get"). |
| `userView`                                                                                                                                                          | [shared.UserView](../../../sdk/models/shared/userview.md)                                                                                                           | :heavy_minus_sign:                                                                                                                                                  | N/A                                                                                                                                                                 |