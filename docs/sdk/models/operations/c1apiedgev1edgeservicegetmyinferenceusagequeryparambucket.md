# C1ApiEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucket

Time bucket granularity. Defaults to TB_TIME_BUCKET_DAY when unset;
 accepts TB_TIME_BUCKET_DAY or TB_TIME_BUCKET_HOUR.

## Example Usage

```typescript
import { C1ApiEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucket } from "conductorone-sdk-typescript/sdk/models/operations";

let value: C1ApiEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucket =
  "TB_TIME_BUCKET_FIVE_MINUTES";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"TB_TIME_BUCKET_UNSPECIFIED" | "TB_TIME_BUCKET_HOUR" | "TB_TIME_BUCKET_DAY" | "TB_TIME_BUCKET_FIVE_MINUTES" | "TB_TIME_BUCKET_FIFTEEN_MINUTES" | Unrecognized<string>
```