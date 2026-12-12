# CustomRoleServiceAnalyzeResponse

CustomRoleServiceAnalyzeResponse returns the findings.

## Example Usage

```typescript
import { CustomRoleServiceAnalyzeResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceAnalyzeResponse = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `findings`                                                                    | [shared.CustomRoleFinding](../../../sdk/models/shared/customrolefinding.md)[] | :heavy_minus_sign:                                                            | The findings, blocking first.                                                 |
| `version`                                                                     | *number*                                                                      | :heavy_minus_sign:                                                            | The analyzed version number, or 0 for an unsaved definition.                  |