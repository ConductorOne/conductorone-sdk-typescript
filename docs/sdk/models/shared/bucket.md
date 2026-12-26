# Bucket

Bucket width for the usage-over-time table. Unspecified uses hourly buckets.

## Example Usage

```typescript
import { Bucket } from "conductorone-sdk-typescript/sdk/models/shared";

let value: Bucket = "TB_TIME_BUCKET_FIVE_MINUTES";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"TB_TIME_BUCKET_UNSPECIFIED" | "TB_TIME_BUCKET_HOUR" | "TB_TIME_BUCKET_DAY" | "TB_TIME_BUCKET_FIVE_MINUTES" | "TB_TIME_BUCKET_FIFTEEN_MINUTES" | Unrecognized<string>
```