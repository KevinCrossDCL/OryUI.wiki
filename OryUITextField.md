## Available Functions

### OryUICreateTextfield(parameters$)
Creates a textfield and returns a textfield ID. See Available Parameters section below for the options.

### OryUIDeleteTextfield(textfieldID)
Deletes a textfield.

### OryUIGetTextfieldHeight(textfieldID)
Returns the height of the textfield.

### OryUIGetTextfieldWidth(textfieldID)
Returns the width of the textfield.

### OryUIInsertTextfieldListener(textfieldID)
Inserts a textfield listener. Required in order to show the line at the bottom of the textfield when focused, and to move the textfield label.

### OryUIUpdateTextfield(textfieldID, parameters$)
Updates a textfield. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| backgroundColor | The background colour of the textfield. Requires RGB values, or RGBA. Comma delimited. |
| backgroundColorID | The background colour of the textfield. Requires a MakeColor() value/id. |
| depth | The depth of the textfield. |
| inputText | The text shown in the textfield. |
| inputType | The type of textfield. Accepts int, integer, str, and string. |
| labelText | The label and placeholder text shown in the textfield. |
| maxLength | The max number of characters accepted in the textfield. |
| position | The x and y position where the textfield should be placed, comma delimited. |
| size | The width and height of the textfield, comma delimited. Accepts decimals. ** Height is currently ignored ** |
| strokeColor | The colour of the textfield active line and label. Requires RGB values, or RGBA. Comma delimited. |
| strokeColorID | The colour of the textfield active line and label. Requires a MakeColor() value/id. |
| width | The width of the textfield. Accepts decimals. |
| x | The x position where the textfield should be placed. |
| y | The y position where the textfield should be placed. |