# TextFieldWithPresets

TextFieldWithPresets renders a free-text input alongside a list of presets
 that you define. Picking a preset fills the input, and the user can still
 edit the text before submitting.

## Example Usage

```typescript
import { TextFieldWithPresets } from "conductorone-sdk-typescript/sdk/models/shared";

let value: TextFieldWithPresets = {};
```

## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `multiline`                                                               | *boolean*                                                                 | :heavy_minus_sign:                                                        | Render the input as a multiline textarea.                                 |
| `presets`                                                                 | [shared.TextFieldPreset](../../../sdk/models/shared/textfieldpreset.md)[] | :heavy_minus_sign:                                                        | The presets offered to the user, in display order.                        |