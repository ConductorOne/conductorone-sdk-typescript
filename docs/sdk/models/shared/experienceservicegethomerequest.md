# ExperienceServiceGetHomeRequest

The ExperienceServiceGetHomeRequest message gets the caller's home summary.

## Example Usage

```typescript
import { ExperienceServiceGetHomeRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetHomeRequest = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `itemsPerSection`                                                         | *number*                                                                  | :heavy_minus_sign:                                                        | The number of items to return in each section, from 0 to 10. 0 returns 3. |