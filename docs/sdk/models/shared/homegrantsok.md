# HomeGrantsOk

A loaded expiring access section.

## Example Usage

```typescript
import { HomeGrantsOk } from "conductorone-sdk-typescript/sdk/models/shared";

let value: HomeGrantsOk = {};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `hasMore`                                             | *boolean*                                             | :heavy_minus_sign:                                    | True when there are more items than returned.         |
| `items`                                               | [shared.Grant](../../../sdk/models/shared/grant.md)[] | :heavy_minus_sign:                                    | The first items.                                      |