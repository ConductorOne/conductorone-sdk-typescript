# RequestPriority

Request tier for Gemini publisher models on a Vertex Chat route target. Omit to keep Google's default behavior.
 Provider connections do not accept a tier.

## Example Usage

```typescript
import { RequestPriority } from "conductorone-sdk-typescript/sdk/models/shared";

let value: RequestPriority =
  "EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_UNSPECIFIED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_UNSPECIFIED" | "EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_PRIORITY" | "EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_FLEX" | "EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_PROVISIONED_ONLY" | "EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_SHARED_ONLY" | Unrecognized<string>
```