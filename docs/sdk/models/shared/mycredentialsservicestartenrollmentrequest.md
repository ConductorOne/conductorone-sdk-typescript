# MyCredentialsServiceStartEnrollmentRequest

MyCredentialsServiceStartEnrollmentRequest begins enrolling a new native sign-in credential.

## Example Usage

```typescript
import { MyCredentialsServiceStartEnrollmentRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialsServiceStartEnrollmentRequest = {
  credentialType: "CREDENTIAL_TYPE_UPSTREAM_IDP",
};
```

## Fields

| Field                                                                                                                                                     | Type                                                                                                                                                      | Required                                                                                                                                                  | Description                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credentialType`                                                                                                                                          | [shared.MyCredentialsServiceStartEnrollmentRequestCredentialType](../../../sdk/models/shared/mycredentialsservicestartenrollmentrequestcredentialtype.md) | :heavy_check_mark:                                                                                                                                        | Type of credential to enroll. Must be one of the user's allowed_enrollment_types.                                                                         |