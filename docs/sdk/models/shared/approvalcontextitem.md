# ApprovalContextItem

One piece of evidence shown with an approval.

## Example Usage

```typescript
import { ApprovalContextItem } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalContextItem = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `label`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | The label, such as "Risk".                                                                    |
| `observedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `source`                                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | Where the evidence came from.                                                                 |
| `value`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | The value.                                                                                    |