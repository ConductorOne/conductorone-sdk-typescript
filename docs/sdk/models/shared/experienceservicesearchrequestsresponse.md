# ExperienceServiceSearchRequestsResponse

The ExperienceServiceSearchRequestsResponse message returns one page of requests, newest first. A page may contain fewer requests than requested while next_page_token is set.

## Example Usage

```typescript
import { ExperienceServiceSearchRequestsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchRequestsResponse = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `nextPageToken`                                                         | *string*                                                                | :heavy_minus_sign:                                                      | The token for the next page. Empty when there are no more results.      |
| `requests`                                                              | [shared.RequestSummary](../../../sdk/models/shared/requestsummary.md)[] | :heavy_minus_sign:                                                      | The requests.                                                           |