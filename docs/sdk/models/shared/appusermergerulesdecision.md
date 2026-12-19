# AppUserMergeRulesDecision

Why a rules merge plan paired two accounts and which one it keeps.

## Example Usage

```typescript
import { AppUserMergeRulesDecision } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AppUserMergeRulesDecision = {};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ruleMatch`                                                                                  | [shared.AppUserMergeRuleMatch](../../../sdk/models/shared/appusermergerulematch.md)          | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `ruleSetVersion`                                                                             | *number*                                                                                     | :heavy_minus_sign:                                                                           | The version of the application's merge rules the pair was found with.                        |
| `survivorChosenBy`                                                                           | [shared.SurvivorChosenBy](../../../sdk/models/shared/survivorchosenby.md)                    | :heavy_minus_sign:                                                                           | How the kept account was chosen.                                                             |
| `survivorChosenByUserId`                                                                     | *string*                                                                                     | :heavy_minus_sign:                                                                           | The ID of the user who chose the kept account. Set only when survivor_chosen_by is REVIEWER. |