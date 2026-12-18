# ActivityApproved

An approver approved a step.

## Example Usage

```typescript
import { ActivityApproved } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActivityApproved = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `actor`                                               | [shared.Person](../../../sdk/models/shared/person.md) | :heavy_minus_sign:                                    | N/A                                                   |
| `comment`                                             | *string*                                              | :heavy_minus_sign:                                    | The approver's comment, when given.                   |