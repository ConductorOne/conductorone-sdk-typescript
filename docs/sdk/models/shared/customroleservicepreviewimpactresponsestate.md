# CustomRoleServicePreviewImpactResponseState

Whether the computation has finished. Summary, digest and deltas are empty until READY.

## Example Usage

```typescript
import { CustomRoleServicePreviewImpactResponseState } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServicePreviewImpactResponseState =
  "IMPACT_PREVIEW_STATE_FAILED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"IMPACT_PREVIEW_STATE_UNSPECIFIED" | "IMPACT_PREVIEW_STATE_COMPUTING" | "IMPACT_PREVIEW_STATE_READY" | "IMPACT_PREVIEW_STATE_FAILED" | Unrecognized<string>
```