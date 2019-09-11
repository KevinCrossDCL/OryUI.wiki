## Available Functions

### OryUICreateEditAvatarScreen(parameters$)
Creates a screen where you can edit and set an avatar. Allows you to pan, zoom and rotate an image.

### OryUIDeleteEditAvatarScreen(editAvatarScreenID)
Deletes the edit avatar screen.

### OryUIGetFinalAvatar(editAvatarScreenID)
Returns the final image ID for the cropped and resized avatar.

### OryUIGetEditAvatarCancelButtonReleased(editAvatarScreenID)
Returns whether or not the cancel button was released.

### OryUIGetEditAvatarSaveButtonReleased(editAvatarScreenID)
Returns whether or not the save button was released.

### OryUIInsertEditAvatarScreenListener(editAvatarScreenID)
Required to act on all of the actions you can do on the screen.

### OryUIUpdateEditAvatarScreen(editAvatarScreenID, parameters$)
Updates an edit avatar screen. See Available Parameters section below for the options.

## Available Parameters (all optional)

| Parameter | Description |
| :--- |:---|
| backgroundColor | The colour of the background. Accepts RGB values, and RGBA values (comma delimited) Also accepts MakeColor() value/id, and hex color codes. Default is black. |
| cancelText | The text shown on the cancel button. Default is "Cancel". |
| frameShape | The shape of the frame around the avatar. Default is circle. |
| imageID | The original image before resized or cropped. Requires a LoadImage() value/id.
| maxZoom | The maximum size the image can be zoomed by. Default is 4. |
| saveText | The text shown on the save button. Default is "Save". |

## Example Code

Example
```
sprAvatar = OryUICreateSprite("size:-1,25;color:255,255,255,255;offset:center;position:50,50")
sprAvatarFrame = OryUICreateSprite("size:-1,25;image:" + str(oryUICircleFrameImage) + ";color:244,244,249;offset:center;position:50,50")
fabChangeAvatar = OryUICreateFloatingActionButton("icon:Camera;mini:true;shadow:false;color:58,128,113,255;iconColor:255,255,255,255;attachToSpriteID:" + str(sprAvatarFrame))
OryUIShowFloatingActionButton(fabChangeAvatar)

do
    OryUIStartTrackingTouch()

    if (OryUIGetFloatingActionButtonReleased(fabChangeAvatar))
        OryUIHideFloatingActionButton(fabChangeAvatar)
        avatarChosenImage = 0
        ShowChooseImageScreen()
        repeat
            if (GetRawKeyPressed(27))
                exit
            endif
            Sync()
        until (IsChoosingImage() = 0)
        avatarChosenImage = GetChosenImage()
        if (avatarChosenImage > 0)
            editAvatarScreen = OryUICreateEditAvatarScreen("position:1000,0;frameShape:circle;image:" + str(avatarChosenImage) + ";maxZoom:5;cancelText:Cancel;saveText:Use")
        endif
    endif
    OryUIInsertEditAvatarScreenListener(editAvatarScreen)
    if (OryUIGetEditAvatarCancelButtonReleased(editAvatarScreen))
        SetViewOffset(0, 0)
        OryUIShowFloatingActionButton(fabChangeAvatar)
    endif
    if (OryUIGetFinalAvatar(editAvatarScreen) > 0)
        SetSpriteImage(sprAvatar, OryUIGetFinalAvatar(editAvatarScreen))
        SetViewOffset(0, 0)
        OryUIShowFloatingActionButton(fabChangeAvatar)
    endif
	
    OryUIEndTrackingTouch()
	
    Sync()
loop
```