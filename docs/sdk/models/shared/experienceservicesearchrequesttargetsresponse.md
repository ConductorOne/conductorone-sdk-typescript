# ExperienceServiceSearchRequestTargetsResponse

The ExperienceServiceSearchRequestTargetsResponse message returns people the caller may request access for. When the caller matches the query, they are listed first on the first page.

## Example Usage

```typescript
import { ExperienceServiceSearchRequestTargetsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchRequestTargetsResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `nextPageToken`                                                    | *string*                                                           | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |
| `people`                                                           | [shared.Person](../../../sdk/models/shared/person.md)[]            | :heavy_minus_sign:                                                 | The people, filtered by policy.                                    |