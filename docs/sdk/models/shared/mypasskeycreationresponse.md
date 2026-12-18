# MyPasskeyCreationResponse

MyPasskeyCreationResponse holds the browser's WebAuthn registration result for a new passkey.

## Example Usage

```typescript
import { MyPasskeyCreationResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyPasskeyCreationResponse = {};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `registrationResponseJson`                                                             | *string*                                                                               | :heavy_minus_sign:                                                                     | Serialized WebAuthn RegistrationResponseJSON returned by PublicKeyCredential.toJSON(). |