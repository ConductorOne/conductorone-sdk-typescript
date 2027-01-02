# InsightSecurityIssue

A security issue from an external security tool.

## Example Usage

```typescript
import { InsightSecurityIssue } from "conductorone-sdk-typescript/sdk/models/shared";

let value: InsightSecurityIssue = {};
```

## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `severity`                                    | *string*                                      | :heavy_minus_sign:                            | The issue's severity, as the tool reports it. |
| `value`                                       | *string*                                      | :heavy_minus_sign:                            | The issue.                                    |