# ActivityDenied

An approver denied a step.

## Example Usage

```typescript
import { ActivityDenied } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActivityDenied = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `actor`                                               | [shared.Person](../../../sdk/models/shared/person.md) | :heavy_minus_sign:                                    | N/A                                                   |
| `comment`                                             | *string*                                              | :heavy_minus_sign:                                    | The approver's comment, when given.                   |