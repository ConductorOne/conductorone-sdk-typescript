# Capabilities

What the caller can do in the ServiceNow experience.

## Example Usage

```typescript
import { Capabilities } from "conductorone-sdk-typescript/sdk/models/shared";

let value: Capabilities = {};
```

## Fields

| Field                                                                                                                                | Type                                                                                                                                 | Required                                                                                                                             | Description                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `requestForOthers`                                                                                                                   | *boolean*                                                                                                                            | :heavy_minus_sign:                                                                                                                   | True when SearchRequestTargets returns someone other than the caller. This is a display hint; the person is checked again on submit. |