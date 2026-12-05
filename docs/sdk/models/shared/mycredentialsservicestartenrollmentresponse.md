# MyCredentialsServiceStartEnrollmentResponse

MyCredentialsServiceStartEnrollmentResponse returns the ceremony identifier and enrollment challenge.

This message contains a oneof named challenge. Only a single field of the following list may be set at a time:
  - passkey
  - totp


## Example Usage

```typescript
import { MyCredentialsServiceStartEnrollmentResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialsServiceStartEnrollmentResponse = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `ceremonyId`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | Unique identifier for this enrollment ceremony, passed to FinishEnrollment.                   |
| `passkey`                                                                                     | [shared.MyPasskeyCreationChallenge](../../../sdk/models/shared/mypasskeycreationchallenge.md) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `totp`                                                                                        | [shared.MyTotpEnrollmentChallenge](../../../sdk/models/shared/mytotpenrollmentchallenge.md)   | :heavy_minus_sign:                                                                            | N/A                                                                                           |