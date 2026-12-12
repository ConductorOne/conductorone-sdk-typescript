# InformationStepAction

What a form step asks of the caller.

## Example Usage

```typescript
import { InformationStepAction } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InformationStepAction = {};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `form`                                                                      | [shared.RequestSchemaForm](../../../sdk/models/shared/requestschemaform.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `stepId`                                                                    | *string*                                                                    | :heavy_minus_sign:                                                          | The policy step ID. Send it back when submitting.                           |