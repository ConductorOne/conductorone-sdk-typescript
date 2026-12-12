# Pointer

The version each result carries. Custom roles without it are omitted. Defaults to the latest version.

## Example Usage

```typescript
import { Pointer } from "conductorone-sdk-typescript/sdk/models/operations";

let value: Pointer = "CUSTOM_ROLE_POINTER_DRAFT";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"CUSTOM_ROLE_POINTER_UNSPECIFIED" | "CUSTOM_ROLE_POINTER_LATEST" | "CUSTOM_ROLE_POINTER_DRAFT" | "CUSTOM_ROLE_POINTER_PUBLISHED" | Unrecognized<string>
```