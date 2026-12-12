# AccessConflictListMatch

AccessConflictListMatch is why an entitlement is in one of a conflict
 monitor's lists: added to the list directly, through duties in the list, or
 both.

## Example Usage

```typescript
import { AccessConflictListMatch } from "conductorone-sdk-typescript/sdk/models/shared";

let value: AccessConflictListMatch = {};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `direct`                                                                                  | *boolean*                                                                                 | :heavy_minus_sign:                                                                        | Whether the entitlement was added to the list directly.                                   |
| `duties`                                                                                  | [shared.AccessConflictDutyMatch](../../../sdk/models/shared/accessconflictdutymatch.md)[] | :heavy_minus_sign:                                                                        | The duties in the list that the entitlement is mapped to, ordered by duty<br/> ID, then app. |