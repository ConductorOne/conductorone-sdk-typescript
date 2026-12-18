# DirectoryValues

Whether this list attribute also includes values from every directory account linked to the user. Applies to Additional Email, Additional Username, Employee ID and Manager. UNSPECIFIED keeps the attribute's built-in behavior.

## Example Usage

```typescript
import { DirectoryValues } from "conductorone-sdk-typescript/sdk/models/shared";

let value: DirectoryValues = "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED" | "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE" | "USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE" | Unrecognized<string>
```