# ApprovalDecided

The caller's decision.

## Example Usage

```typescript
import { ApprovalDecided } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalDecided = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `decidedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `decision`                                                                                    | [shared.ApprovalDecidedDecision](../../../sdk/models/shared/approvaldecideddecision.md)       | :heavy_minus_sign:                                                                            | The decision.                                                                                 |