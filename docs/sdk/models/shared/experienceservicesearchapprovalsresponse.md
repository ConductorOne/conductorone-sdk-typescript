# ExperienceServiceSearchApprovalsResponse

The ExperienceServiceSearchApprovalsResponse message returns one page of approvals. Open approvals are ordered by request creation time, oldest first. History is ordered by request creation time, newest first, with one approval for each step the caller approved, denied, or reassigned. A page can hold fewer than page_size approvals while next_page_token is set.

## Example Usage

```typescript
import { ExperienceServiceSearchApprovalsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchApprovalsResponse = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `approvals`                                                               | [shared.ApprovalSummary](../../../sdk/models/shared/approvalsummary.md)[] | :heavy_minus_sign:                                                        | The approvals.                                                            |
| `nextPageToken`                                                           | *string*                                                                  | :heavy_minus_sign:                                                        | The token for the next page. Empty when there are no more results.        |