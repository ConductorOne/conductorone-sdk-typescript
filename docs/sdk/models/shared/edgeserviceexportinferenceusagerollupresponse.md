# EdgeServiceExportInferenceUsageRollupResponse

EdgeServiceExportInferenceUsageRollupResponse carries the generated export file.

## Example Usage

```typescript
import { EdgeServiceExportInferenceUsageRollupResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EdgeServiceExportInferenceUsageRollupResponse = {};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `content`                                     | *string*                                      | :heavy_minus_sign:                            | The file bytes.                               |
| `contentType`                                 | *string*                                      | :heavy_minus_sign:                            | MIME type of content.                         |
| `filename`                                    | *string*                                      | :heavy_minus_sign:                            | Suggested file name, including the extension. |