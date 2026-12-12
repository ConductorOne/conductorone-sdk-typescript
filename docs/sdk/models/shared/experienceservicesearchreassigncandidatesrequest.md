# ExperienceServiceSearchReassignCandidatesRequest

The ExperienceServiceSearchReassignCandidatesRequest message lists people the current step may be reassigned to.

## Example Usage

```typescript
import { ExperienceServiceSearchReassignCandidatesRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchReassignCandidatesRequest = {};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `approvalId`                                                  | *string*                                                      | :heavy_minus_sign:                                            | The approval ID.                                              |
| `pageSize`                                                    | *number*                                                      | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `pageToken`                                                   | *string*                                                      | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `query`                                                       | *string*                                                      | :heavy_minus_sign:                                            | Text matched against name and email.                          |