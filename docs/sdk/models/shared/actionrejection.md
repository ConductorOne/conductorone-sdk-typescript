# ActionRejection

A change that was not accepted. No retry is implied by this result.

## Example Usage

```typescript
import { ActionRejection } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActionRejection = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `fieldIds`                                                                          | *string*[]                                                                          | :heavy_minus_sign:                                                                  | For invalid form values, the names of missing or invalid fields.                    |
| `reason`                                                                            | [shared.ActionRejectionReason](../../../sdk/models/shared/actionrejectionreason.md) | :heavy_minus_sign:                                                                  | Why the change was rejected.                                                        |