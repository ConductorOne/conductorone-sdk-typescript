# MCPServerCustomHeaderView

MCPServerCustomHeaderView describes a configured custom header. Secret
 values are never returned.

## Example Usage

```typescript
import { MCPServerCustomHeaderView } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MCPServerCustomHeaderView = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `name`                                                                | *string*                                                              | :heavy_minus_sign:                                                    | HTTP header name.                                                     |
| `secret`                                                              | *boolean*                                                             | :heavy_minus_sign:                                                    | Whether the value is a secret.                                        |
| `setBy`                                                               | [shared.SetBy](../../../sdk/models/shared/setby.md)                   | :heavy_minus_sign:                                                    | Who supplies the value.                                               |
| `value`                                                               | *string*                                                              | :heavy_minus_sign:                                                    | The value of an admin-set header that is not secret. Empty otherwise. |
| `valueConfigured`                                                     | *boolean*                                                             | :heavy_minus_sign:                                                    | Whether an admin-set value is stored.                                 |