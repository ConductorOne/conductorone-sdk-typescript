# ~~ChallengeRequired~~

ChallengeRequired asks for an additional factor before the sign-in completes.

 Deprecated: Sign-in policies use Allow with a floor_level or Deny.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

## Example Usage

```typescript
import { ChallengeRequired } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ChallengeRequired = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `types`                                                                                 | [shared.ChallengeRequiredTypes](../../../sdk/models/shared/challengerequiredtypes.md)[] | :heavy_minus_sign:                                                                      | The credential types that may satisfy the challenge.                                    |