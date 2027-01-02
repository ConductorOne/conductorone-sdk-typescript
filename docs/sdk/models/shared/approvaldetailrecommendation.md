# ApprovalDetailRecommendation

The decision ConductorOne recommends. Set only for an approval step while it is current and assigned to the caller.

## Example Usage

```typescript
import { ApprovalDetailRecommendation } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ApprovalDetailRecommendation = "RECOMMENDATION_APPROVE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"RECOMMENDATION_UNSPECIFIED" | "RECOMMENDATION_APPROVE" | "RECOMMENDATION_DENY" | "RECOMMENDATION_REVIEW" | Unrecognized<string>
```