## Available Functions

### OryUICreateSprite(parameters$)
Creates a sprite and returns a sprite ID. See Available Parameters section below for the options.

### OryUIPinSpriteToBottomCentreOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to the bottom center of sprite B.

### OryUIPinSpriteToBottomLeftOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to the bottom left of sprite B.

### OryUIPinSpriteToBottomRightOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to the bottom right of sprite B.

### OryUIPinSpriteToCentreLeftOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to centre left of sprite B.

### OryUIPinSpriteToCentreOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to centre of sprite B.

### OryUIPinSpriteToCentreRightOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to centre right of sprite B.

### OryUIPinSpriteToSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to sprite B.

### OryUIPinSpriteToTopCentreOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to top centre of sprite B.

### OryUIPinSpriteToTopLeftOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to top left of sprite B.

### OryUIPinSpriteToTopRightOfSprite(spriteA, spriteB, offsetX#, offsetY#)
Pins sprite A to top right of sprite B.

### OryUIUpdateSprite(parameters$)
Updates a specific sprite. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| angle | The angle of the sprite. |
| color | The colour of the sprite. Requires RGB values, or RGBA. Comma delimited. |
| colorID | The colour of the sprite. Requires a MakeColor() value/id. |
| depth | The depth of the sprite. |
| fixToScreen | Fixes the sprite to the screen. |
| group | The group number of the sprite. |
| height | The height of the sprite. Accepts decimals. |
| imageID | Apply an image to the sprite. Requires a LoadImage() value/id. |
| offset | The x and y position where the offset should be placed, comma delimited. Also accepts a single value 'center'. Accepts decimals. |
| position | The x and y position where the sprite should be placed, comma delimited. |
| size | The width and height of the sprite, comma delimited. Also accepts -1 in either one to create a square sprite. Accepts decimals. |
| spriteShader | Apply a sprite shader to the sprite. Requires a LoadSpriteShader() value/id. |
| width | The width of the sprite. Accepts decimals. |
| x | The x position where the sprite should be placed. |
| y | The y position where the sprite should be placed. |

## Example Code

Example
```
sprBox1 = OryUICreateSprite("size:20,-1;color:231,76,60;offset:center;angle:45;position:50,50")
sprBox2 = OryUICreateSprite("size:10,-1;color:230,126,34;offset:center")
sprBox3 = OryUICreateSprite("size:5,-1;color:241,196,15;offset:center")
sprBox4 = OryUICreateSprite("size:5,-1;color:241,196,15;offset:center")
OryUIPinSpriteToCentreOfSprite(sprBox2, sprBox1, 0, 0)
OryUIPinSpriteToCentreLeftOfSprite(sprBox3, sprBox2, 0, 0)
OryUIPinSpriteToCentreRightOfSprite(sprBox4, sprBox2, 0, 0)

do
    angle# = angle# + 1
    OryUIUpdateSprite(sprBox3, "angle:" + str(angle#))
    OryUIUpdateSprite(sprBox4, "angle:" + str(angle#))
	
    Sync()
loop
```