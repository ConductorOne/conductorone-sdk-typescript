# TBObservedModelTokens

TBObservedModelTokens summarizes one reported token metric for the selected window.

## Example Usage

```typescript
import { TBObservedModelTokens } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBObservedModelTokens = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `averagePerRequest`                                                                | *number*                                                                           | :heavy_minus_sign:                                                                 | Mean observed tokens per request with this metric, including its reported retries. |
| `total`                                                                            | *string*                                                                           | :heavy_minus_sign:                                                                 | Sum across contacted attempts that reported this metric.                           |