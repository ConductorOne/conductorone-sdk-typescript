# WithdrawBlockedReason

Why withdrawal is blocked. Unspecified when the reason is not known.

## Example Usage

```typescript
import { WithdrawBlockedReason } from "conductorone-sdk-typescript/sdk/models/shared";

let value: WithdrawBlockedReason = "WITHDRAW_BLOCKED_REASON_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"WITHDRAW_BLOCKED_REASON_UNSPECIFIED" | "WITHDRAW_BLOCKED_REASON_PROVISIONING_STARTED" | Unrecognized<string>
```