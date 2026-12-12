# HomeRequestsOk

A loaded requests section.

## Example Usage

```typescript
import { HomeRequestsOk } from "conductorone-sdk-typescript/sdk/models/shared";

let value: HomeRequestsOk = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `hasMore`                                                               | *boolean*                                                               | :heavy_minus_sign:                                                      | True when there are more items than returned.                           |
| `items`                                                                 | [shared.RequestSummary](../../../sdk/models/shared/requestsummary.md)[] | :heavy_minus_sign:                                                      | The first items.                                                        |