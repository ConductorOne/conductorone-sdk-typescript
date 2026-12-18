# MyPasskeyCreationChallenge

MyPasskeyCreationChallenge holds WebAuthn creation options for registering a new passkey.

## Example Usage

```typescript
import { MyPasskeyCreationChallenge } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyPasskeyCreationChallenge = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `creationOptionsJson`                                                                          | *string*                                                                                       | :heavy_minus_sign:                                                                             | Serialized WebAuthn PublicKeyCredentialCreationOptionsJSON for navigator.credentials.create(). |