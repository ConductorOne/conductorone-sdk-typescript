# InsightPeerAccess

How many people in a peer group have the access.

This message contains a oneof named scope. Only a single field of the following list may be set at a time:
  - organization
  - application
  - attribute
  - manager


## Example Usage

```typescript
import { InsightPeerAccess } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InsightPeerAccess = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `application`                                                                       | [shared.PeerScopeApplication](../../../sdk/models/shared/peerscopeapplication.md)   | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `attribute`                                                                         | [shared.PeerScopeAttribute](../../../sdk/models/shared/peerscopeattribute.md)       | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `manager`                                                                           | [shared.PeerScopeManager](../../../sdk/models/shared/peerscopemanager.md)           | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `organization`                                                                      | [shared.PeerScopeOrganization](../../../sdk/models/shared/peerscopeorganization.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `total`                                                                             | *number*                                                                            | :heavy_minus_sign:                                                                  | The number of people in the group.                                                  |
| `withAccess`                                                                        | *number*                                                                            | :heavy_minus_sign:                                                                  | The number of people in the group who have the access.                              |