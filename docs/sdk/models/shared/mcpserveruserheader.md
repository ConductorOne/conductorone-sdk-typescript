# MCPServerUserHeader

MCPServerUserHeader is a header the connecting user supplies a value for.

## Example Usage

```typescript
import { MCPServerUserHeader } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MCPServerUserHeader = {};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `name`                                                        | *string*                                                      | :heavy_minus_sign:                                            | HTTP header name.                                             |
| `secret`                                                      | *boolean*                                                     | :heavy_minus_sign:                                            | Whether the value is a secret, so the input should be masked. |