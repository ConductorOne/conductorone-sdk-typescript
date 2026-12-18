# ClearAutomationCircuitBreakerRequestDecision

What to do with paused executions. UNSPECIFIED means clear the breaker
 only (backward-compatible default). RUN or CANCEL creates a bulk action
 to resolve them asynchronously.

## Example Usage

```typescript
import { ClearAutomationCircuitBreakerRequestDecision } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ClearAutomationCircuitBreakerRequestDecision =
  "PAUSED_EXECUTION_DECISION_RUN";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"PAUSED_EXECUTION_DECISION_UNSPECIFIED" | "PAUSED_EXECUTION_DECISION_RUN" | "PAUSED_EXECUTION_DECISION_CANCEL" | Unrecognized<string>
```