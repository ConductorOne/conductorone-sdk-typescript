# TaskSource

The channel through which this task was created.

## Example Usage

```typescript
import { TaskSource } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TaskSource = "SOURCE_C1";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"SOURCE_UNSPECIFIED" | "SOURCE_C1" | "SOURCE_JIRA" | "SOURCE_SLACK" | "SOURCE_COPILOT_AGENTS" | "SOURCE_SERVICENOW" | Unrecognized<string>
```