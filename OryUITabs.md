## Available Functions

### OryUICreateTabs(parameters$)
Creates a tabs component and returns a tabs ID. See Available Parameters section below for the options.

### OryUIDeleteTabs(tabsID)
Deletes a tabs component.

### OryUIGetTabsButtonCount(tabsID)
Returns the number of tabs in the tabs component.

### OryUIGetTabsReleasedID(tabsID)
Returns the tab id/index in the tabs component that was released.

### OryUIGetTabsReleasedText(tabsID)
Returns the tab text in the tabs component that was released.

### OryUIInsertTabsButton(tabsID, index, parameters$)
Inserts a tab into the tabs component at the chosen location. At the moment -1 is the only accepted index, which will put a new tab at the end of the tabs.

### OryUIInsertTabsListener(tabsID)
Required to register tabs activity.

### OryUISetTabsCount(tabsID)
Sets the number of tabs in the tabs component. Will remove or add tabs to the required amount.

### OryUIUpdateTabs(tabsID, parameters$)
Updates a tabs component. See Available Parameters section below for the options.

### OryUIUpdateTabsButton(tabsID, buttonID, parameters$)
Updates a specific tab in a tabs component. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| activeColor | The colour of the active line and text when tab is selected. Requires RGB values, or RGBA. Comma delimited. |
| activeColorID | The colour of the active line and text when tab is selected. Requires a MakeColor() value/id. |
| color | The colour of the tabs. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the tabs. Requires a MakeColor() value/id. |
| depth | The depth of the tabs component. |
| height | The height of the tabs component. Accepts decimals. |
| inactiveColor | The colour of the text when tab is not selected. Requires RGB values, or RGBA. Comma delimited. |
| inactiveColorID | The colour of the text when tab is not selected. Requires a MakeColor() value/id. |
| minPosition | The x and y position where the tabs component stops moving, comma delimited. |
| position | The x and y position where the tabs component should be placed, comma delimited. |
| size | The width and height of the tabs component, comma delimited. Also accepts -1 in either one to create a square button. Accepts decimals. |
| text | The text shown in the tab. |
| width | The width of the tabs component. Accepts decimals. |
| x | The x position where the tabs component should be placed. |
| y | The y position where the tabs component should be placed. |

## Example Code

Example
```
tabs = OryUICreateTabs("")
OryUIInsertTabsButton(tabs, -1, "text:Tab 1")
OryUIInsertTabsButton(tabs, -1, "text:Tab 2")
OryUIInsertTabsButton(tabs, -1, "text:Tab 3")

do
    OryUIInsertTabsListener(tabs)
    if (OryUIGetTabsButtonReleasedText(tabs) = "Tab 1")
        Message("Tab 1 Released")
    endif
    if (OryUIGetTabsButtonReleasedID(tabs) = 2)
        Message("Tab 2 Released")
    endif
    if (OryUIGetTabsButtonReleasedID(tabs) = 3)
        Message("Tab 3 Released")
    endif
	
    Sync()
loop
```