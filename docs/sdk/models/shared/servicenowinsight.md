# ServiceNowInsight

One insight about a request, ready to display. Insights are ordered by tone, most severe first.

This message contains a oneof named kind. Only a single field of the following list may be set at a time:
  - cost
  - accountStatus
  - employmentStatus
  - lastUsed
  - risk
  - compliance
  - peerAccess
  - accessConflict
  - externalSecurity


## Example Usage

```typescript
import { ServiceNowInsight } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ServiceNowInsight = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `accessConflict`                                                                        | [shared.InsightAccessConflict](../../../sdk/models/shared/insightaccessconflict.md)     | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `accountStatus`                                                                         | [shared.InsightAccountStatus](../../../sdk/models/shared/insightaccountstatus.md)       | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `compliance`                                                                            | [shared.InsightCompliance](../../../sdk/models/shared/insightcompliance.md)             | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `cost`                                                                                  | [shared.InsightCost](../../../sdk/models/shared/insightcost.md)                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `employmentStatus`                                                                      | [shared.InsightEmploymentStatus](../../../sdk/models/shared/insightemploymentstatus.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `externalSecurity`                                                                      | [shared.InsightExternalSecurity](../../../sdk/models/shared/insightexternalsecurity.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `id`                                                                                    | *string*                                                                                | :heavy_minus_sign:                                                                      | The insight ID.                                                                         |
| `lastUsed`                                                                              | [shared.InsightLastUsed](../../../sdk/models/shared/insightlastused.md)                 | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `peerAccess`                                                                            | [shared.InsightPeerAccess](../../../sdk/models/shared/insightpeeraccess.md)             | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `risk`                                                                                  | [shared.InsightRisk](../../../sdk/models/shared/insightrisk.md)                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `tone`                                                                                  | [shared.Tone](../../../sdk/models/shared/tone.md)                                       | :heavy_minus_sign:                                                                      | How the insight bears on the access decision.                                           |