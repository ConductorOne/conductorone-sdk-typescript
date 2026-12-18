# MyTotpEnrollmentChallenge

MyTotpEnrollmentChallenge holds the shared secret and settings for adding an authenticator app.

## Example Usage

```typescript
import { MyTotpEnrollmentChallenge } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MyTotpEnrollmentChallenge = {};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `digits`                                                                                     | *number*                                                                                     | :heavy_minus_sign:                                                                           | Number of digits in each one-time code.                                                      |
| `otpauthUri`                                                                                 | *string*                                                                                     | :heavy_minus_sign:                                                                           | otpauth:// URI encoding the shared secret and settings for QR code display.                  |
| `period`                                                                                     | *string*                                                                                     | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `secret`                                                                                     | *string*                                                                                     | :heavy_minus_sign:                                                                           | Base32-encoded shared secret for manual entry into an authenticator app. Returned only once. |