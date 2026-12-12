# ServiceNowPolicyStep

A policy step.

## Example Usage

```typescript
import { ServiceNowPolicyStep } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ServiceNowPolicyStep = {};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `count`                                                    | *number*                                                   | :heavy_minus_sign:                                         | The number of steps in the policy.                         |
| `displayName`                                              | *string*                                                   | :heavy_minus_sign:                                         | The step name.                                             |
| `id`                                                       | *string*                                                   | :heavy_minus_sign:                                         | The step ID. Send it back with a decision or reassignment. |
| `index`                                                    | *number*                                                   | :heavy_minus_sign:                                         | The step's position, starting at 1.                        |