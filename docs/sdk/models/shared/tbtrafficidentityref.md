# TBTrafficIdentityRef

TBTrafficIdentityRef references a directory or OAuth administration object.

## Example Usage

```typescript
import { TBTrafficIdentityRef } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBTrafficIdentityRef = {};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `displayName`                                                                             | *string*                                                                                  | :heavy_minus_sign:                                                                        | Human-readable name, when available.                                                      |
| `id`                                                                                      | *string*                                                                                  | :heavy_minus_sign:                                                                        | Unique identifier of the target object.                                                   |
| `kind`                                                                                    | *string*                                                                                  | :heavy_minus_sign:                                                                        | Kind of the target: user, service_principal, device, oauth_authorization, or application. |