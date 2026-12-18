# ExperienceServiceAddRequestCommentResponse

The ExperienceServiceAddRequestCommentResponse message returns the request after the comment was accepted. It does not identify the recorded comment event; list activity to see it. An error or lost response does not prove that no comment was recorded; refresh activity before deciding whether to post again.

## Example Usage

```typescript
import { ExperienceServiceAddRequestCommentResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceAddRequestCommentResponse = {};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [shared.RequestDetail](../../../sdk/models/shared/requestdetail.md) | :heavy_minus_sign:                                                  | N/A                                                                 |