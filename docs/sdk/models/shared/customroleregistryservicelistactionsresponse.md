# CustomRoleRegistryServiceListActionsResponse

CustomRoleRegistryServiceListActionsResponse returns one page of actions.

## Example Usage

```typescript
import { CustomRoleRegistryServiceListActionsResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleRegistryServiceListActionsResponse = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `catalogVersion`                                                                | *number*                                                                        | :heavy_minus_sign:                                                              | The current action catalog version.                                             |
| `list`                                                                          | [shared.ActionCatalogEntry](../../../sdk/models/shared/actioncatalogentry.md)[] | :heavy_minus_sign:                                                              | The actions on this page, ordered by ID.                                        |
| `nextPageToken`                                                                 | *string*                                                                        | :heavy_minus_sign:                                                              | The token for the next page, empty on the last page.                            |