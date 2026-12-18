# CustomRoleFindingAction

FindingAction is one remedy offered by a finding.

## Example Usage

```typescript
import { CustomRoleFindingAction } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleFindingAction = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `jsonPatch`                                                                                     | *string*                                                                                        | :heavy_minus_sign:                                                                              | For FINDING_ACTION_KIND_FIX, an RFC 6902 JSON Patch against the definition.                     |
| `kind`                                                                                          | [shared.CustomRoleFindingActionKind](../../../sdk/models/shared/customrolefindingactionkind.md) | :heavy_minus_sign:                                                                              | The kind of remedy.                                                                             |
| `label`                                                                                         | *string*                                                                                        | :heavy_minus_sign:                                                                              | The label shown for the remedy.                                                                 |