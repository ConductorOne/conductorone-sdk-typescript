# CappedCount

A count that stops at a small limit, for badges.

## Example Usage

```typescript
import { CappedCount } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CappedCount = {};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `count`                                                             | *number*                                                            | :heavy_minus_sign:                                                  | The number of items, at most 10.                                    |
| `hasMore`                                                           | *boolean*                                                           | :heavy_minus_sign:                                                  | True when there are more items than count. Show the count as "10+". |