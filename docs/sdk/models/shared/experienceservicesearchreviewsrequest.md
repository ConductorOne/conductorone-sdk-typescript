# ExperienceServiceSearchReviewsRequest

The ExperienceServiceSearchReviewsRequest message lists open access reviews where the caller has review items, as in ConductorOne's reviewer list.

## Example Usage

```typescript
import { ExperienceServiceSearchReviewsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchReviewsRequest = {};
```

## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `pageSize`                                                       | *number*                                                         | :heavy_minus_sign:                                               | The page size, from 0 to 50. 0 returns the default page size.    |
| `pageToken`                                                      | *string*                                                         | :heavy_minus_sign:                                               | The page token from a previous response.                         |
| `workRemainingOnly`                                              | *boolean*                                                        | :heavy_minus_sign:                                               | Return only reviews with items currently assigned to the caller. |