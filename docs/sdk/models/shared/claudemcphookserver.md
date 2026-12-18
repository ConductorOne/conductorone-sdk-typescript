# ClaudeMCPHookServer

ClaudeMCPHookServer describes configuration provenance, not a transport identity.

## Example Usage

```typescript
import { ClaudeMCPHookServer } from "conductorone-sdk-typescript/sdk/models/shared";

let value: ClaudeMCPHookServer = {};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                         | *string*                                                                                                       | :heavy_minus_sign:                                                                                             | Configured server name.                                                                                        |
| `source`                                                                                                       | *string*                                                                                                       | :heavy_minus_sign:                                                                                             | Claude Code's source label. It is not trusted as proof of enrollment or ownership.                             |
| `url`                                                                                                          | *string*                                                                                                       | :heavy_minus_sign:                                                                                             | Optional endpoint URL reported by the hook. When supplied, both name and URL must agree with the registration. |