# TBTrafficRequestDiagnostics

TBTrafficRequestDiagnostics contains recorded request details, when available.

## Example Usage

```typescript
import { TBTrafficRequestDiagnostics } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBTrafficRequestDiagnostics = {};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `authRejectionDetail`                                                                     | *string*                                                                                  | :heavy_minus_sign:                                                                        | Additional authentication rejection code, if recorded.                                    |
| `client`                                                                                  | [shared.TBTrafficIdentityRef](../../../sdk/models/shared/tbtrafficidentityref.md)         | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `principal`                                                                               | [shared.TBTrafficIdentityRef](../../../sdk/models/shared/tbtrafficidentityref.md)         | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `responseBytesSent`                                                                       | *boolean*                                                                                 | :heavy_minus_sign:                                                                        | Whether the Edge handed response body bytes to the client connection before cancellation. |
| `responseHeadWaitMs`                                                                      | *string*                                                                                  | :heavy_minus_sign:                                                                        | Milliseconds spent waiting for the response head before cancellation.                     |
| `sourceIp`                                                                                | *string*                                                                                  | :heavy_minus_sign:                                                                        | Client IP address observed by the Edge.                                                   |
| `userAgent`                                                                               | *string*                                                                                  | :heavy_minus_sign:                                                                        | User-Agent header reported by the client.                                                 |