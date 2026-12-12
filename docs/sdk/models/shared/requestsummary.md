# RequestSummary

A request in a list.

## Example Usage

```typescript
import { RequestSummary } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestSummary = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `access`                                                                                      | [shared.Access](../../../sdk/models/shared/access.md)                                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | The request ID.                                                                               |
| `requestedBy`                                                                                 | [shared.Person](../../../sdk/models/shared/person.md)                                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `requestedFor`                                                                                | [shared.Person](../../../sdk/models/shared/person.md)                                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [shared.RequestSummaryStatus](../../../sdk/models/shared/requestsummarystatus.md)             | :heavy_minus_sign:                                                                            | The request's status.                                                                         |