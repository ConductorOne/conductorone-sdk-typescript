# ServiceNowReviewSubject

Who or what has the access under review.

This message contains a oneof named subject. Only a single field of the following list may be set at a time:
  - user
  - other


## Example Usage

```typescript
import { ServiceNowReviewSubject } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ServiceNowReviewSubject = {};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `other`                                                                       | [shared.ReviewOtherSubject](../../../sdk/models/shared/reviewothersubject.md) | :heavy_minus_sign:                                                            | N/A                                                                           |
| `user`                                                                        | [shared.Person](../../../sdk/models/shared/person.md)                         | :heavy_minus_sign:                                                            | N/A                                                                           |