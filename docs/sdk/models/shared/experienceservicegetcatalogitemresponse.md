# ExperienceServiceGetCatalogItemResponse

The ExperienceServiceGetCatalogItemResponse message returns an item, its availability and its request configuration.

This message contains a oneof named availability. Only a single field of the following list may be set at a time:
  - available
  - hasAccess
  - requestPending


## Example Usage

```typescript
import { ExperienceServiceGetCatalogItemResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetCatalogItemResponse = {};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `available`                                                                                 | [shared.CatalogItemAvailable](../../../sdk/models/shared/catalogitemavailable.md)           | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `continueInC1`                                                                              | [shared.ContinueInC1](../../../sdk/models/shared/continueinc1.md)                           | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `hasAccess`                                                                                 | [shared.CatalogItemHasAccess](../../../sdk/models/shared/catalogitemhasaccess.md)           | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `item`                                                                                      | [shared.CatalogItem](../../../sdk/models/shared/catalogitem.md)                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `owners`                                                                                    | [shared.Person](../../../sdk/models/shared/person.md)[]                                     | :heavy_minus_sign:                                                                          | Up to 10 app owners shown to requesters. Currently not populated.                           |
| `requestConfig`                                                                             | [shared.RequestConfig](../../../sdk/models/shared/requestconfig.md)                         | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `requestPending`                                                                            | [shared.CatalogItemRequestPending](../../../sdk/models/shared/catalogitemrequestpending.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |