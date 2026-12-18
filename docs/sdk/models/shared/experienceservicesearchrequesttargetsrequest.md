# ExperienceServiceSearchRequestTargetsRequest

The ExperienceServiceSearchRequestTargetsRequest message lists people the caller may request access for, as in the ConductorOne request form: the caller, then all enabled users for super administrators and access request administrators or help desk, otherwise the people the caller manages.

## Example Usage

```typescript
import { ExperienceServiceSearchRequestTargetsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchRequestTargetsRequest = {};
```

## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `pageSize`                                                    | *number*                                                      | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `pageToken`                                                   | *string*                                                      | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `query`                                                       | *string*                                                      | :heavy_minus_sign:                                            | Text matched against name and email.                          |