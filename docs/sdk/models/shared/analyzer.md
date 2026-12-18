# Analyzer

The analyzer that reported the finding.

## Example Usage

```typescript
import { Analyzer } from "conductorone-sdk-typescript/sdk/models/shared";

let value: Analyzer = "ANALYZER_INVARIANT";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ANALYZER_UNSPECIFIED" | "ANALYZER_VALIDATION" | "ANALYZER_LINT" | "ANALYZER_CONTAINMENT" | "ANALYZER_INVARIANT" | "ANALYZER_ESCALATION" | "ANALYZER_MUTATION" | Unrecognized<string>
```