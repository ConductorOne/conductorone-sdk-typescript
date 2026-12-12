# EdgeInferenceCustomEndpointHeader

EdgeInferenceCustomEndpointHeader is a configured outbound HTTP header.

This message contains a oneof named value. Only a single field of the following list may be set at a time:
  - plain
  - secret


## Example Usage

```typescript
import { EdgeInferenceCustomEndpointHeader } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceCustomEndpointHeader = {};
```

## Fields

| Field                                                                                                                                                                                                     | Type                                                                                                                                                                                                      | Required                                                                                                                                                                                                  | Description                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                                                                                    | *string*                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                        | A case-insensitive HTTP field name, unique within this endpoint.                                                                                                                                          |
| `plain`                                                                                                                                                                                                   | *string*                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                        | A literal, non-sensitive header value. An empty value is allowed.<br/>This field is part of the `value` oneof.<br/>See the documentation for `c1.api.edge.v1.EdgeInferenceCustomEndpointHeader` for more details. |
| `secret`                                                                                                                                                                                                  | [shared.EdgeVaultSecretRef](../../../sdk/models/shared/edgevaultsecretref.md)                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                        | N/A                                                                                                                                                                                                       |