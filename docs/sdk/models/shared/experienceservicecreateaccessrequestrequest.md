# ExperienceServiceCreateAccessRequestRequest

The ExperienceServiceCreateAccessRequestRequest message submits one item for one person through the same ConductorOne request operations the web app uses. Requesting access the person already has extends it when it expires. A call has a processing budget of at most 15 seconds; an error or lost response may leave creation uncertain.

## Example Usage

```typescript
import { ExperienceServiceCreateAccessRequestRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceCreateAccessRequestRequest = {};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `item`                                                                                                                           | [shared.RequestItemInput](../../../sdk/models/shared/requestiteminput.md)                                                        | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |
| `requestedForUserId`                                                                                                             | *string*                                                                                                                         | :heavy_minus_sign:                                                                                                               | The person access is requested for. Defaults to the caller. ConductorOne checks whether the caller may request for other people. |