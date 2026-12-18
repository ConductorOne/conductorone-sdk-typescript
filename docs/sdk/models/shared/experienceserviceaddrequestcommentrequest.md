# ExperienceServiceAddRequestCommentRequest

The ExperienceServiceAddRequestCommentRequest message adds a comment to a request.

## Example Usage

```typescript
import { ExperienceServiceAddRequestCommentRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceAddRequestCommentRequest = {};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `requestId`        | *string*           | :heavy_minus_sign: | The request ID.    |
| `text`             | *string*           | :heavy_minus_sign: | The comment text.  |