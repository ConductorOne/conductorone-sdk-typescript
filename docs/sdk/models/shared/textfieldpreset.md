# TextFieldPreset

TextFieldPreset is a single selectable preset for a TextFieldWithPresets field.

## Example Usage

```typescript
import { TextFieldPreset } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TextFieldPreset = {};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `displayName`                                                                    | *string*                                                                         | :heavy_minus_sign:                                                               | Optional label for the preset. Clients that don't support labels show the value. |
| `value`                                                                          | *string*                                                                         | :heavy_minus_sign:                                                               | Text written into the field when the preset is picked.                           |