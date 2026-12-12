# TBUsageFirstByte

TBUsageFirstByte summarizes the time until the upstream response headers arrived.

## Example Usage

```typescript
import { TBUsageFirstByte } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBUsageFirstByte = {};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `clientCancelledCount`                                                                     | *string*                                                                                   | :heavy_minus_sign:                                                                         | Number of requests marked as cancelled by the client.                                      |
| `maxMs`                                                                                    | *number*                                                                                   | :heavy_minus_sign:                                                                         | Maximum first-byte latency in milliseconds, absent when there are no measurements.         |
| `measuredRequestCount`                                                                     | *string*                                                                                   | :heavy_minus_sign:                                                                         | Number of requests with a positive first-byte measurement.                                 |
| `over30SecondsCount`                                                                       | *string*                                                                                   | :heavy_minus_sign:                                                                         | Number of measured requests strictly over 30 seconds.                                      |
| `p50Ms`                                                                                    | *number*                                                                                   | :heavy_minus_sign:                                                                         | Median first-byte latency in milliseconds, absent when there are no measurements.          |
| `p95Ms`                                                                                    | *number*                                                                                   | :heavy_minus_sign:                                                                         | 95th percentile first-byte latency in milliseconds, absent when there are no measurements. |
| `requestCount`                                                                             | *string*                                                                                   | :heavy_minus_sign:                                                                         | Number of hosted inference requests in this model group.                                   |