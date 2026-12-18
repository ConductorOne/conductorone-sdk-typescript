# EffectiveDirectoryValues

The behavior C1 applies: directory_values when set, otherwise the attribute's built-in default. Never UNSPECIFIED for the attributes listed on directory_values.

## Example Usage

```typescript
import { EffectiveDirectoryValues } from "conductorone-sdk-typescript/sdk/models/shared";

let value: EffectiveDirectoryValues =
  "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED" | "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE" | "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE" | Unrecognized<string>
```