# HomeApprovalsOk

A loaded approvals section.

## Example Usage

```typescript
import { HomeApprovalsOk } from "conductorone-sdk-typescript/sdk/models/shared";

let value: HomeApprovalsOk = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `hasMore`                                                                 | *boolean*                                                                 | :heavy_minus_sign:                                                        | True when there are more items than returned.                             |
| `items`                                                                   | [shared.ApprovalSummary](../../../sdk/models/shared/approvalsummary.md)[] | :heavy_minus_sign:                                                        | The first items.                                                          |