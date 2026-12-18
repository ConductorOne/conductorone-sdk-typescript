# ExperienceServiceSearchCatalogResponse

The ExperienceServiceSearchCatalogResponse message returns one page of requestable items. Rows do not say whether the person already has or has requested the item; GetCatalogItem returns that.
 A page may contain fewer items than requested, or none, while next_page_token is set; keep paging until it is empty.
 Credential offerings are not listed.

## Example Usage

```typescript
import { ExperienceServiceSearchCatalogResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceSearchCatalogResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `items`                                                            | [shared.CatalogItem](../../../sdk/models/shared/catalogitem.md)[]  | :heavy_minus_sign:                                                 | The requestable items.                                             |
| `nextPageToken`                                                    | *string*                                                           | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |