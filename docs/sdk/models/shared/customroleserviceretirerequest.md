# CustomRoleServiceRetireRequest

CustomRoleServiceRetireRequest retires one version.

## Example Usage

```typescript
import { CustomRoleServiceRetireRequest } from "conductorone-sdk-typescript/sdk/models/shared";

let value: CustomRoleServiceRetireRequest = {};
```

## Fields

| Field                                                                                                                                             | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `previewId`                                                                                                                                       | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | A RETIRE preview computed against the current published version and bindings. Required when version is the<br/> published version; ignored otherwise. |
| `reason`                                                                                                                                          | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | Why the version is retired. Required for the published version; optional for a draft.                                                             |
| `version`                                                                                                                                         | *number*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | The version to retire: the draft or the published version. A version in any other state fails with<br/> FailedPrecondition.                       |