# ExperienceServiceListRequestActivityResponse

The ExperienceServiceListRequestActivityResponse message returns one page of the request's history, newest first. Events the caller may not see are omitted.

## Example Usage

```typescript
import { ExperienceServiceListRequestActivityResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceListRequestActivityResponse = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `events`                                                              | [shared.ActivityEvent](../../../sdk/models/shared/activityevent.md)[] | :heavy_minus_sign:                                                    | The events.                                                           |
| `nextPageToken`                                                       | *string*                                                              | :heavy_minus_sign:                                                    | The token for the next page. Empty when there are no more results.    |