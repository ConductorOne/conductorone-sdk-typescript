# EnforcementState

Whether the published version of the custom role is enforced, whichever version this view selects.
 Unspecified when no version is published, and in lists: it is set on get and on the responses of create, update, publish and retire.
 The findings of the published version, from Analyze, say why a role is fenced.

## Example Usage

```typescript
import { EnforcementState } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EnforcementState = "CUSTOM_ROLE_ENFORCEMENT_STATE_FENCED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CUSTOM_ROLE_ENFORCEMENT_STATE_UNSPECIFIED" | "CUSTOM_ROLE_ENFORCEMENT_STATE_ACTIVE" | "CUSTOM_ROLE_ENFORCEMENT_STATE_FENCED" | "CUSTOM_ROLE_ENFORCEMENT_STATE_STALE" | Unrecognized<string>
```