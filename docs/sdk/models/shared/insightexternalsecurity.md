# InsightExternalSecurity

A finding from an external security tool.

This message contains a oneof named finding. Only a single field of the following list may be set at a time:
  - riskScore
  - issue


## Example Usage

```typescript
import { InsightExternalSecurity } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InsightExternalSecurity = {};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `issue`                                                                                          | [shared.InsightSecurityIssue](../../../sdk/models/shared/insightsecurityissue.md)                | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `riskScore`                                                                                      | [shared.InsightRiskScore](../../../sdk/models/shared/insightriskscore.md)                        | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `source`                                                                                         | *string*                                                                                         | :heavy_minus_sign:                                                                               | The display name of the app that reported the finding. Empty when the caller cannot see the app. |