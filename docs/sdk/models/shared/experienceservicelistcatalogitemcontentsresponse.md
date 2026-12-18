# ExperienceServiceListCatalogItemContentsResponse

The ExperienceServiceListCatalogItemContentsResponse message returns one page of the access an access profile includes, for the caller.
 A page may contain fewer items than requested while next_page_token is set. Credential offerings included in a profile are not listed.

## Example Usage

```typescript
import { ExperienceServiceListCatalogItemContentsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceListCatalogItemContentsResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `items`                                                            | [shared.Access](../../../sdk/models/shared/access.md)[]            | :heavy_minus_sign:                                                 | The included entitlements and roles within scopes.                 |
| `nextPageToken`                                                    | *string*                                                           | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |