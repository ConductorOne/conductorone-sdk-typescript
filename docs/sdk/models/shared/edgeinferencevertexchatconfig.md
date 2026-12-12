# EdgeInferenceVertexChatConfig

EdgeInferenceVertexChatConfig configures serving for Vertex AI Chat Completions.

## Example Usage

```typescript
import { EdgeInferenceVertexChatConfig } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeInferenceVertexChatConfig = {};
```

## Fields

| Field                                                                                                                                                       | Type                                                                                                                                                        | Required                                                                                                                                                    | Description                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `location`                                                                                                                                                  | *string*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                          | Serving location. A provider connection requires global. A route target accepts global, us, or eu<br/> and defaults to global when omitted.                 |
| `projectId`                                                                                                                                                 | *string*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                          | ID of the serving project, which may differ from the service account's project.                                                                             |
| `requestPriority`                                                                                                                                           | [shared.RequestPriority](../../../sdk/models/shared/requestpriority.md)                                                                                     | :heavy_minus_sign:                                                                                                                                          | Request tier for Gemini publisher models on a Vertex Chat route target. Omit to keep Google's default behavior.<br/> Provider connections do not accept a tier. |