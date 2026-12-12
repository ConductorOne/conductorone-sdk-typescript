# MyPasskeyDetails

MyPasskeyDetails holds non-secret display metadata for an enrolled passkey.

## Example Usage

```typescript
import { MyPasskeyDetails } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyPasskeyDetails = {};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `backupEligible`                                                                                            | *boolean*                                                                                                   | :heavy_minus_sign:                                                                                          | Whether the passkey is eligible to be backed up and synced by the authenticator. Read-only.                 |
| `backupState`                                                                                               | *boolean*                                                                                                   | :heavy_minus_sign:                                                                                          | Whether the passkey is currently backed up by the authenticator. Read-only.                                 |
| `transports`                                                                                                | *string*[]                                                                                                  | :heavy_minus_sign:                                                                                          | Authenticator transports reported at registration (for example internal, hybrid, usb, nfc, ble). Read-only. |