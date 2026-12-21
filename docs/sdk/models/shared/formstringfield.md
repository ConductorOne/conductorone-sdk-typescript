# FormStringField

The StringField message.

This message contains a oneof named view. Only a single field of the following list may be set at a time:
  - textField
  - passwordField
  - selectField
  - pickerField
  - dateField
  - textFieldWithPresets


## Example Usage

```typescript
import { FormStringField } from "conductorone-sdk-typescript/sdk/models/shared";

let value: FormStringField = {};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `dateField`                                                                        | [shared.DateField](../../../sdk/models/shared/datefield.md)                        | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `defaultValue`                                                                     | *string*                                                                           | :heavy_minus_sign:                                                                 | The defaultValue field.                                                            |
| `passwordField`                                                                    | [shared.PasswordField](../../../sdk/models/shared/passwordfield.md)                | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `pickerField`                                                                      | [shared.PickerField](../../../sdk/models/shared/pickerfield.md)                    | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `placeholder`                                                                      | *string*                                                                           | :heavy_minus_sign:                                                                 | The placeholder field.                                                             |
| `regexErrorMessage`                                                                | *string*                                                                           | :heavy_minus_sign:                                                                 | Shown when the value does not match rules.pattern. Empty uses the default message. |
| `rules`                                                                            | [shared.StringRules](../../../sdk/models/shared/stringrules.md)                    | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `selectField`                                                                      | [shared.SelectField](../../../sdk/models/shared/selectfield.md)                    | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `textField`                                                                        | [shared.TextField](../../../sdk/models/shared/textfield.md)                        | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `textFieldWithPresets`                                                             | [shared.TextFieldWithPresets](../../../sdk/models/shared/textfieldwithpresets.md)  | :heavy_minus_sign:                                                                 | N/A                                                                                |