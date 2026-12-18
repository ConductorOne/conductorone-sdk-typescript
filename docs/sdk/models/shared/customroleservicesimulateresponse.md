# CustomRoleServiceSimulateResponse

CustomRoleServiceSimulateResponse returns the user's effective actions under the version.

## Example Usage

```typescript
import { CustomRoleServiceSimulateResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceSimulateResponse = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `actionsGained`                                                                                   | *string*[]                                                                                        | :heavy_minus_sign:                                                                                | Actions the user would gain against their current access.                                         |
| `actionsLost`                                                                                     | *string*[]                                                                                        | :heavy_minus_sign:                                                                                | Actions the user would lose against their current access.                                         |
| `bound`                                                                                           | *boolean*                                                                                         | :heavy_minus_sign:                                                                                | Whether the user is assigned to the compiled role today.                                          |
| `decisions`                                                                                       | [shared.CustomRoleSimulatedDecision](../../../sdk/models/shared/customrolesimulateddecision.md)[] | :heavy_minus_sign:                                                                                | The decision on the named resource, when one was given.                                           |
| `effectiveActions`                                                                                | [shared.CustomRoleSimulatedAction](../../../sdk/models/shared/customrolesimulatedaction.md)[]     | :heavy_minus_sign:                                                                                | The actions the user holds through this custom role under the version, with the granting rule.    |
| `permissionsAdded`                                                                                | *string*[]                                                                                        | :heavy_minus_sign:                                                                                | Permissions the user would gain at the gate.                                                      |
| `permissionsRemoved`                                                                              | *string*[]                                                                                        | :heavy_minus_sign:                                                                                | Permissions the user would lose at the gate.                                                      |
| `version`                                                                                         | *number*                                                                                          | :heavy_minus_sign:                                                                                | The simulated version number.                                                                     |