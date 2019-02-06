# OryUI Documentation

Here you will find details for each of the UI components that's currently available with OryUI, including a list of the parameters that are available for each one and some example usage code.

## OryUIButton
### Available parameters (all optional)
* **color** : The colour of the button. Requires RGB values, or RGBA. Comma delimited.
* **colorID** : The colour of the button. Requires a MakeColor() value/id.
* **depth** : The depth of the button.
* **imageID** : Apply an image to the whole button background. Requires a LoadImage() value/id.
* **offset** : The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals.
* **position** : The x and y position where the button should be placed, comma delimited.
* **size** : The width and height of the button, comma delimited. Also accepts -1 in either one to create a square button. Accepts decimals.
* **text** : The text shown on the button.
* **textAlignment** : The alignment of the text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2.
* **textColor** : The colour of the button text. Requires RGB values, or RGBA. Comma delimited.
* **textSize** : The size of the button text. Accepts decimals.

## OryUICard
### Available parameters (all optional)
* **autoHeight** : If true the card will resize to fit the content text. Accepts the values true, false, 0, and 1.
* **color** : The background colour of the card. Requires RGB values, or RGBA. Comma delimited.
* **colorID** : The colour of the card. Requires a MakeColor() value/id.
* **contentText** : The text shown in the body of the card. The main content.
* **contentTextAlignment** : The alignment of the content text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2.
* **contentTextColor** : The colour of the content text. Requires RGB values, or RGBA. Comma delimited.
* **contentTextColorID** : The colour of the content text. Requires a MakeColor() value/id.
* **contentTextSize** : The size of the content text. Accepts decimals.
* **depth** : The depth of the card.
* **imageID** : Apply an image to the whole card background. Requires a LoadImage() value/id.
* **offset** : The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals.
* **position** : The x and y position where the card should be placed, comma delimited.
* **size** : The width and height of the card, comma delimited. Also accepts -1 in either one to create a square card. Accepts decimals.
* **titleText** : The text shown in the title of the card.
* **titleTextAlignment** : The alignment of the title text. Accepts left, center, and right. Also accepts the numeric values 0, 1, and 2.
* **titleTextColor** : The colour of the title text. Requires RGB values, or RGBA. Comma delimited.
* **titleTextColorID** : The colour of the title text. Requires a MakeColor() value/id.
* **titleTextSize** : The size of the title text. Accepts decimals.

## OryUIList
### Available parameters (all optional)
* **depth** : The depth of the list.
* **itemSize** : The width and height of each list item, comma delimited. Accepts decimals.
* **noOfLeftLines** : The number of lines on the left side of each list item. Accepts 0, 1, or 2.
* **noOfRightLines** : The number of lines on the right side of each list item. Accepts 0, 1, or 2.
* **position** : The x and y position where the list should be placed, comma delimited.
* **showLeftThumbnail** : Shows a thumbnail/avatar image on the left if true. Accepts 0, 1, true, or false.		
* **size** : The width and height of the list, comma delimited. Accepts decimals. **Height is currently ignored**

## OryUIListItem
### Available parameters (all optional)
* **color** : The background colour of the list item. Requires RGB values, or RGBA. Comma delimited.
* **colorID** : The colour of the list item. Requires a MakeColor() value/id.
* **leftLine1Text** : The text shown in line 1 on the left.
* **leftLine1TextColor** : The colour of the text in line 1 on the left. Requires RGB values, or RGBA. Comma delimited.
* **leftLine1TextColorID** : The colour of the text in line 1 on the left. Requires a MakeColor() value/id.
* **leftLine1TextSize** : The size of the text in line 1 on the left. Accepts decimals.
* **leftLine2Text** : The text shown in line 2 on the left.
* **leftLine2TextColor** : The colour of the text in line 2 on the left. Requires RGB values, or RGBA. Comma delimited.
* **leftLine2TextColorID** : The colour of the text in line 2 on the left. Requires a MakeColor() value/id.
* **leftLine2TextSize** : The size of the text in line 2 on the left. Accepts decimals.
* **leftThumbnailImageID** : Apply an image to the left of the list item. Requires a LoadImage() value/id.
* **rightLine1Text** : The text shown in line 1 on the right.
* **rightLine1TextColor** : The colour of the text in line 1 on the right. Requires RGB values, or RGBA. Comma delimited.
* **rightLine1TextColorID** : The colour of the text in line 1 on the right. Requires a MakeColor() value/id.
* **rightLine1TextSize** : The size of the text in line 1 on the right. Accepts decimals.
* **rightLine2Text** : The text shown in line 2 on the right.
* **rightLine2TextColor** : The colour of the text in line 2 on the right. Requires RGB values, or RGBA. Comma delimited.
* **rightLine2TextColorID** : The colour of the text in line 2 on the right. Requires a MakeColor() value/id.
* **rightLine2TextSize** : The size of the text in line 2 on the right. Accepts decimals.

## OryUISprite
### Available parameters (all optional)
Details to be added very soon

## OryUIText
### Available parameters (all optional)
Details to be added very soon