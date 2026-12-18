# ExperienceServiceGetContextResponse

The ExperienceServiceGetContextResponse message returns the caller's identity and capabilities.

## Example Usage

```typescript
import { ExperienceServiceGetContextResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetContextResponse = {};
```

## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `approvalsWaiting`                                                | [shared.CappedCount](../../../sdk/models/shared/cappedcount.md)   | :heavy_minus_sign:                                                | N/A                                                               |
| `capabilities`                                                    | [shared.Capabilities](../../../sdk/models/shared/capabilities.md) | :heavy_minus_sign:                                                | N/A                                                               |
| `reviewsWaiting`                                                  | [shared.CappedCount](../../../sdk/models/shared/cappedcount.md)   | :heavy_minus_sign:                                                | N/A                                                               |
| `tenantDisplayName`                                               | *string*                                                          | :heavy_minus_sign:                                                | The ConductorOne organization's display name.                     |
| `user`                                                            | [shared.Person](../../../sdk/models/shared/person.md)             | :heavy_minus_sign:                                                | N/A                                                               |