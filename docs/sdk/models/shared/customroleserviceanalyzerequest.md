# CustomRoleServiceAnalyzeRequest

CustomRoleServiceAnalyzeRequest analyzes a saved version or an unsaved definition.

This message contains a oneof named target. Only a single field of the following list may be set at a time:
  - selector
  - definition


## Example Usage

```typescript
import { CustomRoleServiceAnalyzeRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceAnalyzeRequest = {};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `analyzers`                                                                                 | [shared.Analyzers](../../../sdk/models/shared/analyzers.md)[]                               | :heavy_minus_sign:                                                                          | The analyzers to run. Empty runs every registered analyzer.                                 |
| `baseline`                                                                                  | [shared.CustomRoleVersionSelector](../../../sdk/models/shared/customroleversionselector.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `definition`                                                                                | [shared.CustomRoleDefinition](../../../sdk/models/shared/customroledefinition.md)           | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `selector`                                                                                  | [shared.CustomRoleVersionSelector](../../../sdk/models/shared/customroleversionselector.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |