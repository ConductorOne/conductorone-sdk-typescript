# ActionCatalogEntry

ActionCatalogEntry maps one stable action ID to the permissions it grants.

## Example Usage

```typescript
import { ActionCatalogEntry } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActionCatalogEntry = {};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `action`                                                                                  | *string*                                                                                  | :heavy_minus_sign:                                                                        | Short name used in a definition rule's actions list. id is resource_type + "." + action.  |
| `description`                                                                             | *string*                                                                                  | :heavy_minus_sign:                                                                        | One plain-language sentence on what a holder of the action can do.                        |
| `effect`                                                                                  | [shared.ActionCatalogEntryEffect](../../../sdk/models/shared/actioncatalogentryeffect.md) | :heavy_minus_sign:                                                                        | What the action does to the resource.                                                     |
| `id`                                                                                      | *string*                                                                                  | :heavy_minus_sign:                                                                        | Stable action ID, "<resource_type>.<action>". Never renamed.                              |
| `permissions`                                                                             | *string*[]                                                                                | :heavy_minus_sign:                                                                        | Permissions granted by this action, "permission/<pkg>.<Service>.<Method>".                |
| `resourceType`                                                                            | *string*                                                                                  | :heavy_minus_sign:                                                                        | Resource type, equal to the prefix of id.                                                 |
| `state`                                                                                   | [shared.ActionCatalogEntryState](../../../sdk/models/shared/actioncatalogentrystate.md)   | :heavy_minus_sign:                                                                        | Admission state of the action.                                                            |
| `writesFacts`                                                                             | [shared.FactWrite](../../../sdk/models/shared/factwrite.md)[]                             | :heavy_minus_sign:                                                                        | Facts the action changes.                                                                 |