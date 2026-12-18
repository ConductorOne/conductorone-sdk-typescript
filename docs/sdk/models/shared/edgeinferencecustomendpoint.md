# EdgeInferenceCustomEndpoint

HTTPS settings for a custom OpenAI-compatible endpoint.

## Example Usage

```typescript
import { EdgeInferenceCustomEndpoint } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceCustomEndpoint = {};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `auth`                                                                                                        | [shared.Auth](../../../sdk/models/shared/auth.md)                                                             | :heavy_minus_sign:                                                                                            | Authentication used for requests to this endpoint.                                                            |
| `baseUrl`                                                                                                     | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | HTTPS base URL with a lowercase DNS host and no trailing slash.                                               |
| `headers`                                                                                                     | [shared.EdgeInferenceCustomEndpointHeader](../../../sdk/models/shared/edgeinferencecustomendpointheader.md)[] | :heavy_minus_sign:                                                                                            | Up to 16 additional headers for chat and model listing.                                                       |