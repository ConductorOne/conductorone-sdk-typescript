# ExperienceServiceSearchGrantsResponse

The ExperienceServiceSearchGrantsResponse message returns one page of the caller's access, in ConductorOne's native grant search order. The order is stable across pages but is not alphabetical; an application's grants can span pages.

## Example Usage

```typescript
import { ExperienceServiceSearchGrantsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchGrantsResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `grants`                                                           | [shared.Grant](../../../sdk/models/shared/grant.md)[]              | :heavy_minus_sign:                                                 | The grants.                                                        |
| `nextPageToken`                                                    | *string*                                                           | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |