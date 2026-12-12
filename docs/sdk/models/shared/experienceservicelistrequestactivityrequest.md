# ExperienceServiceListRequestActivityRequest

The ExperienceServiceListRequestActivityRequest message lists a request's history.

## Example Usage

```typescript
import { ExperienceServiceListRequestActivityRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceListRequestActivityRequest = {};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `pageSize`                                                    | *number*                                                      | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `pageToken`                                                   | *string*                                                      | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `requestId`                                                   | *string*                                                      | :heavy_minus_sign:                                            | The request ID.                                               |