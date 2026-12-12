# CustomRoleFindingEvidence

FindingEvidence explains a finding with a stable code and, where applicable, a concrete example.

## Example Usage

```typescript
import { CustomRoleFindingEvidence } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleFindingEvidence = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `actionId`                                                                          | *string*                                                                            | :heavy_minus_sign:                                                                  | An example action ID.                                                               |
| `code`                                                                              | *string*                                                                            | :heavy_minus_sign:                                                                  | A stable reason code, for example "CONDITION_NOT_ADMITTED" or "UNCONDITIONAL_RULE". |
| `fact`                                                                              | *string*                                                                            | :heavy_minus_sign:                                                                  | The fact the finding concerns.                                                      |
| `message`                                                                           | *string*                                                                            | :heavy_minus_sign:                                                                  | A human-readable message.                                                           |
| `relatedActionIds`                                                                  | *string*[]                                                                          | :heavy_minus_sign:                                                                  | Other action IDs involved in the finding.                                           |
| `resourceId`                                                                        | *string*                                                                            | :heavy_minus_sign:                                                                  | An example resource ID.                                                             |
| `resourceType`                                                                      | *string*                                                                            | :heavy_minus_sign:                                                                  | An example resource type.                                                           |
| `userId`                                                                            | *string*                                                                            | :heavy_minus_sign:                                                                  | An example subject the finding applies to.                                          |