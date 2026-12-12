# CustomRoleServiceGetImpactPreviewResponse

CustomRoleServiceGetImpactPreviewResponse returns the preview and one page of deltas.

## Example Usage

```typescript
import { CustomRoleServiceGetImpactPreviewResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceGetImpactPreviewResponse = {};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `nextPageToken`                                                                                                       | *string*                                                                                                              | :heavy_minus_sign:                                                                                                    | The token for the next page of deltas, empty on the last page.                                                        |
| `preview`                                                                                                             | [shared.CustomRoleServicePreviewImpactResponse](../../../sdk/models/shared/customroleservicepreviewimpactresponse.md) | :heavy_minus_sign:                                                                                                    | N/A                                                                                                                   |