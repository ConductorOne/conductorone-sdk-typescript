# EdgeServiceGetInferenceHealthResponse

The EdgeServiceGetInferenceHealthResponse message.

## Example Usage

```typescript
import { EdgeServiceGetInferenceHealthResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceGetInferenceHealthResponse = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `failingCallers`                                                                              | [shared.TBInferenceCallerHealth](../../../sdk/models/shared/tbinferencecallerhealth.md)[]     | :heavy_minus_sign:                                                                            | Callers with at least one failed request, most failed requests first.                         |
| `routes`                                                                                      | [shared.TBInferenceRouteHealth](../../../sdk/models/shared/tbinferenceroutehealth.md)[]       | :heavy_minus_sign:                                                                            | Per-route figures, most requests first.                                                       |
| `routingFailures`                                                                             | [shared.TBInferenceRoutingFailure](../../../sdk/models/shared/tbinferenceroutingfailure.md)[] | :heavy_minus_sign:                                                                            | Requested models that failed routing, most failed requests first.                             |