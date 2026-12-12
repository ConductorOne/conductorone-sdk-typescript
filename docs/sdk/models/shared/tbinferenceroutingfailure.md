# TBInferenceRoutingFailure

TBInferenceRoutingFailure is one requested model that could not be routed.

## Example Usage

```typescript
import { TBInferenceRoutingFailure } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TBInferenceRoutingFailure = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `distinctCallerCount`                                                                         | *string*                                                                                      | :heavy_minus_sign:                                                                            | Distinct callers that made those requests.                                                    |
| `failedRequestCount`                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | Requests for this model that failed routing in the window.                                    |
| `lastSeen`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `reasonCode`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | The error code the most recent failed request received, for example<br/> "unknown_model_route". |
| `requestedModel`                                                                              | *string*                                                                                      | :heavy_minus_sign:                                                                            | The model or route ID the caller asked for.                                                   |