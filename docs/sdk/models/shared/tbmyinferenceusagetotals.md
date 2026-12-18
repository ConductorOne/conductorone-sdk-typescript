# TBMyInferenceUsageTotals

TBMyInferenceUsageTotals aggregates the calling user's inference requests,
 tokens, and estimated costs across the requested time window.

## Example Usage

```typescript
import { TBMyInferenceUsageTotals } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBMyInferenceUsageTotals = {};
```

## Fields

| Field                           | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `billableOutputTokens`          | *string*                        | :heavy_minus_sign:              | The billableOutputTokens field. |
| `cacheReadTokens`               | *string*                        | :heavy_minus_sign:              | The cacheReadTokens field.      |
| `cacheWriteTokens`              | *string*                        | :heavy_minus_sign:              | The cacheWriteTokens field.     |
| `costNanoUsd`                   | *number*                        | :heavy_minus_sign:              | The costNanoUsd field.          |
| `inputTokens`                   | *string*                        | :heavy_minus_sign:              | The inputTokens field.          |
| `judgeCostNanoUsd`              | *number*                        | :heavy_minus_sign:              | The judgeCostNanoUsd field.     |
| `missingUsageRequests`          | *string*                        | :heavy_minus_sign:              | The missingUsageRequests field. |
| `outputTokens`                  | *string*                        | :heavy_minus_sign:              | The outputTokens field.         |
| `pricedRequests`                | *string*                        | :heavy_minus_sign:              | The pricedRequests field.       |
| `reasoningTokens`               | *string*                        | :heavy_minus_sign:              | The reasoningTokens field.      |
| `requestCount`                  | *string*                        | :heavy_minus_sign:              | The requestCount field.         |
| `unpricedRequests`              | *string*                        | :heavy_minus_sign:              | The unpricedRequests field.     |