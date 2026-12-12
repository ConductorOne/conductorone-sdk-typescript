# TaskActionAccepted

An accepted action on a task. Acceptance does not confirm that the policy step or fulfillment completed. Refresh the request or approval to observe current state.

## Example Usage

```typescript
import { TaskActionAccepted } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TaskActionAccepted = {};
```

## Fields

| Field                           | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `requestId`                     | *string*                        | :heavy_minus_sign:              | The affected request's task ID. |
| `taskActionId`                  | *string*                        | :heavy_minus_sign:              | The accepted task action ID.    |