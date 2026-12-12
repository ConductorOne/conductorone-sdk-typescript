# ObjectImage

One permitted image and its owner reference. The reference and pixels are disclosed together, only when the caller may currently read the owner (the person or the application) in ConductorOne.

## Example Usage

```typescript
import { ObjectImage } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ObjectImage = {};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `data`                                                                            | *string*                                                                          | :heavy_minus_sign:                                                                | The canonical, non-animated raster bytes, not an original upload. At most 32 KiB. |
| `height`                                                                          | *number*                                                                          | :heavy_minus_sign:                                                                | The actual encoded height in pixels, from 1 to 128.                               |
| `mimeType`                                                                        | [shared.MimeType](../../../sdk/models/shared/mimetype.md)                         | :heavy_minus_sign:                                                                | The raster format of data. Currently always WebP.                                 |
| `ref`                                                                             | [shared.ObjectImageRef](../../../sdk/models/shared/objectimageref.md)             | :heavy_minus_sign:                                                                | N/A                                                                               |
| `width`                                                                           | *number*                                                                          | :heavy_minus_sign:                                                                | The actual encoded width in pixels, from 1 to 128.                                |