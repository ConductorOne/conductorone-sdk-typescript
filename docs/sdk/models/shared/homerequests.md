# HomeRequests

The requests section of the home summary.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - ok
  - unavailable


## Example Usage

```typescript
import { HomeRequests } from "conductorone-sdk-typescript/sdk/models/shared";

let value: HomeRequests = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ok`                                                                          | [shared.HomeRequestsOk](../../../sdk/models/shared/homerequestsok.md)         | :heavy_minus_sign:                                                            | N/A                                                                           |
| `unavailable`                                                                 | [shared.SectionUnavailable](../../../sdk/models/shared/sectionunavailable.md) | :heavy_minus_sign:                                                            | N/A                                                                           |