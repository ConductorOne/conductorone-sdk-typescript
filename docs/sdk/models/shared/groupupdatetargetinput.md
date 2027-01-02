# GroupUpdateTargetInput

A change to one group that a task applies once approved.

This message contains a oneof named change. Only a single field of the following list may be set at a time:
  - owners


## Example Usage

```typescript
import { GroupUpdateTargetInput } from "conductorone-sdk-typescript/sdk/models/shared";

let value: GroupUpdateTargetInput = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `owners`                                                                            | [shared.GroupOwnerChangeInput](../../../sdk/models/shared/groupownerchangeinput.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |