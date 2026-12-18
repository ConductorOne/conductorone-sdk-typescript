# ExperienceServiceGetHomeResponse

The ExperienceServiceGetHomeResponse message returns the caller's home summary. A section that cannot be loaded is marked unavailable; the others are still returned.

## Example Usage

```typescript
import { ExperienceServiceGetHomeResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetHomeResponse = {};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `approvals`                                                         | [shared.HomeApprovals](../../../sdk/models/shared/homeapprovals.md) | :heavy_minus_sign:                                                  | N/A                                                                 |
| `expiring`                                                          | [shared.HomeGrants](../../../sdk/models/shared/homegrants.md)       | :heavy_minus_sign:                                                  | N/A                                                                 |
| `requests`                                                          | [shared.HomeRequests](../../../sdk/models/shared/homerequests.md)   | :heavy_minus_sign:                                                  | N/A                                                                 |
| `reviews`                                                           | [shared.HomeReviews](../../../sdk/models/shared/homereviews.md)     | :heavy_minus_sign:                                                  | N/A                                                                 |