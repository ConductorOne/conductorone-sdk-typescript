# ExperienceServiceGetApprovalRequest

The ExperienceServiceGetApprovalRequest message gets an approval step assigned to the caller, or a step the caller approved, denied, or reassigned on a request the caller can see.

## Example Usage

```typescript
import { ExperienceServiceGetApprovalRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ExperienceServiceGetApprovalRequest = {};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `approvalId`       | *string*           | :heavy_minus_sign: | The approval ID.   |