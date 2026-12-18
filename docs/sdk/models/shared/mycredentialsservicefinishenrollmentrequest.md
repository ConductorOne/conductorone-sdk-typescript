# MyCredentialsServiceFinishEnrollmentRequest

MyCredentialsServiceFinishEnrollmentRequest completes an enrollment started by StartEnrollment.

This message contains a oneof named response. Only a single field of the following list may be set at a time:
  - passkey
  - totp


## Example Usage

```typescript
import { MyCredentialsServiceFinishEnrollmentRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialsServiceFinishEnrollmentRequest = {};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `displayName`                                                                               | *string*                                                                                    | :heavy_minus_sign:                                                                          | Optional custom display name for the newly enrolled credential.                             |
| `passkey`                                                                                   | [shared.MyPasskeyCreationResponse](../../../sdk/models/shared/mypasskeycreationresponse.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `totp`                                                                                      | [shared.MyTotpEnrollmentResponse](../../../sdk/models/shared/mytotpenrollmentresponse.md)   | :heavy_minus_sign:                                                                          | N/A                                                                                         |