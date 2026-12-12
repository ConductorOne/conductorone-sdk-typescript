# ActivityEvent

An entry in a request's history.

This message contains a oneof named event. Only a single field of the following list may be set at a time:
  - submitted
  - approved
  - denied
  - reassigned
  - informationProvided
  - provisioning
  - granted
  - notConfirmed
  - withdrawn
  - comment
  - expired
  - failed
  - revokeRequested
  - revoked


## Example Usage

```typescript
import { ActivityEvent } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ActivityEvent = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `approved`                                                                                      | [shared.ActivityApproved](../../../sdk/models/shared/activityapproved.md)                       | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `comment`                                                                                       | [shared.ActivityComment](../../../sdk/models/shared/activitycomment.md)                         | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `denied`                                                                                        | [shared.ActivityDenied](../../../sdk/models/shared/activitydenied.md)                           | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `expired`                                                                                       | [shared.ActivityExpired](../../../sdk/models/shared/activityexpired.md)                         | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `failed`                                                                                        | [shared.ActivityFailed](../../../sdk/models/shared/activityfailed.md)                           | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `granted`                                                                                       | [shared.ActivityGranted](../../../sdk/models/shared/activitygranted.md)                         | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `id`                                                                                            | *string*                                                                                        | :heavy_minus_sign:                                                                              | The event ID.                                                                                   |
| `informationProvided`                                                                           | [shared.ActivityInformationProvided](../../../sdk/models/shared/activityinformationprovided.md) | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `notConfirmed`                                                                                  | [shared.ActivityNotConfirmed](../../../sdk/models/shared/activitynotconfirmed.md)               | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `occurredAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)   | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `provisioning`                                                                                  | [shared.ActivityProvisioning](../../../sdk/models/shared/activityprovisioning.md)               | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `reassigned`                                                                                    | [shared.ActivityReassigned](../../../sdk/models/shared/activityreassigned.md)                   | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `revokeRequested`                                                                               | [shared.ActivityRevokeRequested](../../../sdk/models/shared/activityrevokerequested.md)         | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `revoked`                                                                                       | [shared.ActivityRevoked](../../../sdk/models/shared/activityrevoked.md)                         | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `submitted`                                                                                     | [shared.ActivitySubmitted](../../../sdk/models/shared/activitysubmitted.md)                     | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `withdrawn`                                                                                     | [shared.ActivityWithdrawn](../../../sdk/models/shared/activitywithdrawn.md)                     | :heavy_minus_sign:                                                                              | N/A                                                                                             |