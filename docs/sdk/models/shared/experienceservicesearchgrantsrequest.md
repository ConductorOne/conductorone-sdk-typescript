# ExperienceServiceSearchGrantsRequest

The ExperienceServiceSearchGrantsRequest message lists the caller's access.

## Example Usage

```typescript
import { ExperienceServiceSearchGrantsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchGrantsRequest = {};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `appId`                                                       | *string*                                                      | :heavy_minus_sign:                                            | Limit results to one app.                                     |
| `pageSize`                                                    | *number*                                                      | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `pageToken`                                                   | *string*                                                      | :heavy_minus_sign:                                            | The page token from a previous response.                      |