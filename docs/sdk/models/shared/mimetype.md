# MimeType

The raster format of data. Currently always WebP.

## Example Usage

```typescript
import { MimeType } from "conductorone-sdk-typescript/sdk/models/shared";

let value: MimeType = "IMAGE_MIME_TYPE_WEBP";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"IMAGE_MIME_TYPE_UNSPECIFIED" | "IMAGE_MIME_TYPE_PNG" | "IMAGE_MIME_TYPE_WEBP" | "IMAGE_MIME_TYPE_JPEG" | "IMAGE_MIME_TYPE_SVG" | Unrecognized<string>
```