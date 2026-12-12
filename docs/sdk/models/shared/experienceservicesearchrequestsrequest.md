# ExperienceServiceSearchRequestsRequest

The ExperienceServiceSearchRequestsRequest message lists the caller's requests.

## Example Usage

```typescript
import { ExperienceServiceSearchRequestsRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchRequestsRequest = {};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `filter`                                                                                                                        | [shared.Filter](../../../sdk/models/shared/filter.md)                                                                           | :heavy_minus_sign:                                                                                                              | Which requests to list.                                                                                                         |
| `pageSize`                                                                                                                      | *number*                                                                                                                        | :heavy_minus_sign:                                                                                                              | The page size, from 0 to 50. 0 returns the default page size.                                                                   |
| `pageToken`                                                                                                                     | *string*                                                                                                                        | :heavy_minus_sign:                                                                                                              | The page token from a previous response.                                                                                        |
| `state`                                                                                                                         | [shared.ExperienceServiceSearchRequestsRequestState](../../../sdk/models/shared/experienceservicesearchrequestsrequeststate.md) | :heavy_minus_sign:                                                                                                              | Open or closed requests.                                                                                                        |