# ExperienceServiceRevokeGrantResponse

The ExperienceServiceRevokeGrantResponse message returns the created revocation request or a rejection. Access remains until revocation completes; use GetRequest to observe its state. Errors from ConductorOne's revoke operation, such as permission or eligibility failures, are returned as RPC errors.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - requestId
  - rejected


## Example Usage

```typescript
import { ExperienceServiceRevokeGrantResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceRevokeGrantResponse = {};
```

## Fields

| Field                                                                                                                                                                                                            | Type                                                                                                                                                                                                             | Required                                                                                                                                                                                                         | Description                                                                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rejected`                                                                                                                                                                                                       | [shared.ActionRejection](../../../sdk/models/shared/actionrejection.md)                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                                               | N/A                                                                                                                                                                                                              |
| `requestId`                                                                                                                                                                                                      | *string*                                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                               | The revocation request was created, not necessarily fulfilled.<br/>This field is part of the `result` oneof.<br/>See the documentation for `c1.api.servicenow.v1.ExperienceServiceRevokeGrantResponse` for more details. |