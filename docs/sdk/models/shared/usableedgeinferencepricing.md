# UsableEdgeInferencePricing

UsableEdgeInferencePricing describes fixed-point token pricing for an
 inference route, in nano-USD per 1,000,000 tokens (for example, $3.00 per
 million tokens is 3000000000).

## Example Usage

```typescript
import { UsableEdgeInferencePricing } from "conductorone-sdk-typescript/sdk/models/shared";

let value: UsableEdgeInferencePricing = {};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `cacheReadNanoPerMtok`                                           | *number*                                                         | :heavy_minus_sign:                                               | Cached input read token price in nano-USD per 1,000,000 tokens.  |
| `cacheWriteNanoPerMtok`                                          | *number*                                                         | :heavy_minus_sign:                                               | Cached input write token price in nano-USD per 1,000,000 tokens. |
| `inputNanoPerMtok`                                               | *number*                                                         | :heavy_minus_sign:                                               | Input token price in nano-USD per 1,000,000 tokens.              |
| `outputNanoPerMtok`                                              | *number*                                                         | :heavy_minus_sign:                                               | Output token price in nano-USD per 1,000,000 tokens.             |