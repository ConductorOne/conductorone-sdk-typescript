# Person

A person shown in the ServiceNow experience. Fields come from the ConductorOne user records the caller can see, filtered the same way as in the ConductorOne web app.

## Example Usage

```typescript
import { Person } from "conductorone-sdk-typescript/sdk/models/shared";

let value: Person = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `avatar`                                                              | [shared.ObjectImageRef](../../../sdk/models/shared/objectimageref.md) | :heavy_minus_sign:                                                    | N/A                                                                   |
| `displayName`                                                         | *string*                                                              | :heavy_minus_sign:                                                    | The person's display name.                                            |
| `email`                                                               | *string*                                                              | :heavy_minus_sign:                                                    | The person's email address, when the caller can see it.               |
| `id`                                                                  | *string*                                                              | :heavy_minus_sign:                                                    | The ConductorOne user ID.                                             |