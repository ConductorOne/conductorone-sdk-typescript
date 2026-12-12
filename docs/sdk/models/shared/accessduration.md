# AccessDuration

How long requested or granted access lasts.

This message contains a oneof named length. Only a single field of the following list may be set at a time:
  - duration
  - untilRevoked


## Example Usage

```typescript
import { AccessDuration } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AccessDuration = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `duration`                                                                                    | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `label`                                                                                       | *string*                                                                                      | :heavy_minus_sign:                                                                            | The display label, such as "30 days" or "Until revoked".                                      |
| `untilRevoked`                                                                                | [shared.UntilRevoked](../../../sdk/models/shared/untilrevoked.md)                             | :heavy_minus_sign:                                                                            | N/A                                                                                           |