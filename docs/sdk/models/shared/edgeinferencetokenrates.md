# EdgeInferenceTokenRates

Tenant-supplied rates in USD per million tokens.

## Example Usage

```typescript
import { EdgeInferenceTokenRates } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceTokenRates = {};
```

## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `cacheWriteUsd`                                           | *number*                                                  | :heavy_minus_sign:                                        | Rate for prompt-cache writes. Omit to use the input rate. |
| `cachedInputUsd`                                          | *number*                                                  | :heavy_minus_sign:                                        | Rate for cached input. Omit to use the input rate.        |
| `inputUsd`                                                | *number*                                                  | :heavy_minus_sign:                                        | Rate for uncached input.                                  |
| `outputUsd`                                               | *number*                                                  | :heavy_minus_sign:                                        | Rate for output.                                          |