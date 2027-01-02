# RequestDetail

A request with its details and available actions. List its history with ListRequestActivity.

This message contains a oneof named state. Only a single field of the following list may be set at a time:
  - submitted
  - needsInformation
  - pendingApproval
  - provisioning
  - granted
  - notConfirmed
  - denied
  - withdrawn
  - expired
  - failed
  - revokePending
  - revoked
  - awaitingAssignee


## Example Usage

```typescript
import { RequestDetail } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestDetail = {};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `accountName`                                                                                        | *string*                                                                                             | :heavy_minus_sign:                                                                                   | The account's display name, when an account was chosen.                                              |
| `actions`                                                                                            | [shared.RequestActions](../../../sdk/models/shared/requestactions.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `awaitingAssignee`                                                                                   | [shared.RequestAwaitingAssignee](../../../sdk/models/shared/requestawaitingassignee.md)              | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `denied`                                                                                             | [shared.RequestDenied](../../../sdk/models/shared/requestdenied.md)                                  | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `duration`                                                                                           | [shared.AccessDuration](../../../sdk/models/shared/accessduration.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `expired`                                                                                            | [shared.RequestExpired](../../../sdk/models/shared/requestexpired.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `failed`                                                                                             | [shared.RequestFailed](../../../sdk/models/shared/requestfailed.md)                                  | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `granted`                                                                                            | [shared.RequestGranted](../../../sdk/models/shared/requestgranted.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `insights`                                                                                           | [shared.ServiceNowInsight](../../../sdk/models/shared/servicenowinsight.md)[]                        | :heavy_minus_sign:                                                                                   | Insights about the access, ordered most severe first. Only insights the caller can see are returned. |
| `justification`                                                                                      | *string*                                                                                             | :heavy_minus_sign:                                                                                   | The justification given by the requester.                                                            |
| `needsInformation`                                                                                   | [shared.RequestNeedsInformation](../../../sdk/models/shared/requestneedsinformation.md)              | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `notConfirmed`                                                                                       | [shared.RequestNotConfirmed](../../../sdk/models/shared/requestnotconfirmed.md)                      | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `pendingApproval`                                                                                    | [shared.RequestPendingApproval](../../../sdk/models/shared/requestpendingapproval.md)                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `provisioning`                                                                                       | [shared.RequestProvisioning](../../../sdk/models/shared/requestprovisioning.md)                      | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `revokePending`                                                                                      | [shared.RequestRevokePending](../../../sdk/models/shared/requestrevokepending.md)                    | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `revoked`                                                                                            | [shared.RequestRevoked](../../../sdk/models/shared/requestrevoked.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `submitted`                                                                                          | [shared.RequestSubmitted](../../../sdk/models/shared/requestsubmitted.md)                            | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `summary`                                                                                            | [shared.RequestSummary](../../../sdk/models/shared/requestsummary.md)                                | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |
| `withdrawn`                                                                                          | [shared.RequestWithdrawn](../../../sdk/models/shared/requestwithdrawn.md)                            | :heavy_minus_sign:                                                                                   | N/A                                                                                                  |