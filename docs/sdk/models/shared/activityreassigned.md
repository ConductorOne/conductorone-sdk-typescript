# ActivityReassigned

A step was reassigned.

## Example Usage

```typescript
import { ActivityReassigned } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActivityReassigned = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `actor`                                               | [shared.Person](../../../sdk/models/shared/person.md) | :heavy_minus_sign:                                    | N/A                                                   |
| `reason`                                              | *string*                                              | :heavy_minus_sign:                                    | Why the step was reassigned, when given.              |
| `to`                                                  | [shared.Person](../../../sdk/models/shared/person.md) | :heavy_minus_sign:                                    | N/A                                                   |