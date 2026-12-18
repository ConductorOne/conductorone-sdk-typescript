# CheckToolCallResponse

CheckToolCallResponse gives the decision for one attempt, not a grant or a cached authorization.

## Example Usage

```typescript
import { CheckToolCallResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CheckToolCallResponse = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `decision`                                                                                    | [shared.Decision](../../../sdk/models/shared/decision.md)                                     | :heavy_minus_sign:                                                                            | The decision field.                                                                           |
| `decisionId`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | Opaque identifier to send back in outcome reports.                                            |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `message`                                                                                     | *string*                                                                                      | :heavy_minus_sign:                                                                            | Safe guidance to show the user.                                                               |
| `policyRevision`                                                                              | *string*                                                                                      | :heavy_minus_sign:                                                                            | Revision of the local server policy used by the check.                                        |
| `reasonCode`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | Stable code describing the decision.                                                          |
| `serverKey`                                                                                   | *string*                                                                                      | :heavy_minus_sign:                                                                            | The resolved policy key, if the server could be identified.                                   |
| `uiLink`                                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | Optional C1 page for the next step.                                                           |