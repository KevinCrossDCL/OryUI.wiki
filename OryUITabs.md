## Available Functions

### OryUICreateTabs(parameters$)
Creates a tabs component and returns a tabs ID. See Available Parameters section below for the options.

### OryUIDeleteTabs(tabsID)
Deletes a tabs component.

### OryUIGetTabsButtonCount(tabsID)
Returns the number of tabs in the tabs component.

### OryUIGetTabsButtonReleasedIcon(tabsID)
Returns the icon for the tab that was released.

### OryUIGetTabsButtonReleasedID(tabsID)
Returns the tab id/index in the tabs component that was released.

### OryUIGetTabsButtonReleasedName(tabsID)
Returns the name of the tab that was released.

### OryUIGetTabsButtonReleasedText(tabsID)
Returns the tab text in the tabs component that was released.

### OryUIGetTabsHeight(tabsID)
Returns the height of the tabs component.

### OryUIInsertTabsButton(tabsID, index, parameters$)
Inserts a tab into the tabs component at the chosen location. At the moment -1 is the only accepted index, which will put a new tab at the end of the tabs.

### OryUIInsertTabsListener(tabsID)
Required to register tabs activity.

### OryUISetTabsButtonCount(tabsID)
Sets the number of tabs in the tabs component. Will remove or add tabs to the required amount.

### OryUISetTabsButtonSelected(tabsID, index)
Sets the tab that is selected by its index.

### OryUISetTabsButtonSelectedByName(tabsID, name$)
Sets the tab that is selected by its name.

### OryUIUpdateTabs(tabsID, parameters$)
Updates a tabs component. See Available Parameters section below for the options.

### OryUIUpdateTabsButton(tabsID, tabID, parameters$)
Updates a specific tab in a tabs component. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| activeColor | The colour of the active line and text when tab is selected. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| color | The colour of the tabs. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| depth | The depth of the tabs component. |
| height | The height of the tabs component. Accepts decimals. |
| inactiveColor | The colour of the text when tab is not selected. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. |
| minPosition | The x and y position where the tabs component stops moving, comma delimited. |
| name | Sets the name of the tab. |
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