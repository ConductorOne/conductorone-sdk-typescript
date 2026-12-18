# EdgeInferenceDeadlineOnly

EdgeInferenceDeadlineOnly configures the shared route timeout policy.

## Example Usage

```typescript
import { EdgeInferenceDeadlineOnly } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceDeadlineOnly = {};
```

## Fields

| Field                                                                                                                                                                                                                              | Type                                                                                                                                                                                                                               | Required                                                                                                                                                                                                                           | Description                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `responseStartTimeoutMs`                                                                                                                                                                                                           | *number*                                                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                 | Failover only. Time in milliseconds from send to response headers or, for streams,<br/> the first semantic event. Zero uses the remaining route time; otherwise it must<br/> be shorter than the route deadline (five minutes by default). |