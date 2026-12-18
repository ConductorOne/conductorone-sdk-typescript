# MyCredentialInput

MyCredential represents a sign-in credential enrolled for the currently authenticated user.

This message contains a oneof named details. Only a single field of the following list may be set at a time:
  - passkey


## Example Usage

```typescript
import { MyCredentialInput } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyCredentialInput = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `displayName`                                                                       | *string*                                                                            | :heavy_minus_sign:                                                                  | Human-readable name for this credential.                                            |
| `passkey`                                                                           | [shared.MyPasskeyDetailsInput](../../../sdk/models/shared/mypasskeydetailsinput.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |