# ResourceTypeEntry

ResourceTypeEntry summarizes one resource type that has action catalog entries.

## Example Usage

```typescript
import { ResourceTypeEntry } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ResourceTypeEntry = {};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `actionCount`                                          | *number*                                               | :heavy_minus_sign:                                     | Number of action catalog entries on the resource type. |
| `conditionCount`                                       | *number*                                               | :heavy_minus_sign:                                     | Number of conditions admitted for the resource type.   |
| `resourceType`                                         | *string*                                               | :heavy_minus_sign:                                     | Resource type, for example "task".                     |