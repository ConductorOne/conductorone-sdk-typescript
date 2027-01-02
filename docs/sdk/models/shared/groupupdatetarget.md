# GroupUpdateTarget

A change to one group that a task applies once approved.

This message contains a oneof named change. Only a single field of the following list may be set at a time:
  - owners


## Example Usage

```typescript
import { GroupUpdateTarget } from "conductorone-sdk-typescript/sdk/models/shared";

let value: GroupUpdateTarget = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `appId`                                                                   | *string*                                                                  | :heavy_minus_sign:                                                        | The ID of the group's app.                                                |
| `appResourceId`                                                           | *string*                                                                  | :heavy_minus_sign:                                                        | The ID of the group.                                                      |
| `appResourceTypeId`                                                       | *string*                                                                  | :heavy_minus_sign:                                                        | The ID of the group's resource type.                                      |
| `owners`                                                                  | [shared.GroupOwnerChange](../../../sdk/models/shared/groupownerchange.md) | :heavy_minus_sign:                                                        | N/A                                                                       |