# WithdrawBlocked

Withdrawal is not possible now.

## Example Usage

```typescript
import { WithdrawBlocked } from "conductorone-sdk-typescript/sdk/models/shared";

let value: WithdrawBlocked = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `reason`                                                                            | [shared.WithdrawBlockedReason](../../../sdk/models/shared/withdrawblockedreason.md) | :heavy_minus_sign:                                                                  | Why withdrawal is blocked. Unspecified when the reason is not known.                |