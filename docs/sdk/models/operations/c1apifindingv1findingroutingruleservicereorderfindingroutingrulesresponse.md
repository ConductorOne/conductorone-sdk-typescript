# C1ApiFindingV1FindingRoutingRuleServiceReorderFindingRoutingRulesResponse

## Example Usage

```typescript
import { C1ApiFindingV1FindingRoutingRuleServiceReorderFindingRoutingRulesResponse } from "conductorone-sdk-typescript/sdk/models/operations";

let value:
  C1ApiFindingV1FindingRoutingRuleServiceReorderFindingRoutingRulesResponse = {
    contentType: "<value>",
    statusCode: 423057,
  };
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `contentType`                                                                                                 | *string*                                                                                                      | :heavy_check_mark:                                                                                            | HTTP response content type for this operation                                                                 |
| `statusCode`                                                                                                  | *number*                                                                                                      | :heavy_check_mark:                                                                                            | HTTP response status code for this operation                                                                  |
| `rawResponse`                                                                                                 | [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)                                         | :heavy_check_mark:                                                                                            | Raw HTTP response; suitable for custom response parsing                                                       |
| `reorderFindingRoutingRulesResponse`                                                                          | [shared.ReorderFindingRoutingRulesResponse](../../../sdk/models/shared/reorderfindingroutingrulesresponse.md) | :heavy_minus_sign:                                                                                            | Successful response                                                                                           |