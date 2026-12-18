# CatalogItemRequestPending

A request for the access is already pending.

## Example Usage

```typescript
import { CatalogItemRequestPending } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CatalogItemRequestPending = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `requestId`                                                                                    | *string*                                                                                       | :heavy_minus_sign:                                                                             | The pending request ID. Empty unless the caller opened or receives the request and may see it. |