# Engines
Engines are a way to keep code consistent and make it easier to develop games. If you have a good engine, you can build a good game ontop of that. Engines are instrumental in a way that makes it so the game can run something and the ROM is usually just to make something you can actually play. There are a few 'engines' in this game, but the way this game handles 'engines' is by offloading functions & rbxsignals to other module scripts, so the main script can use that code to create menus, gameplay & such.

As of writing, there are 4 engines (may change):
* Rendering Engine (Basic Rendering & tweening & sounds for some reason)
* Game Engine (More complex rendering of more complex things)
* Saving Engine (Everything to do with save data, but not saving the data. Just pulling data from the save file)
* Input Engine (Everything to do with inputs)

Now, some certain engines may look redundant, like the Input Engine, but they are there for a reason.

The next sections will explain exactly what each engine does, with extra details. Just so you know, you can look at the code in the repo, which their names will have no spaces, and a lowercase first character for the first word, and then add .lua at the end (eg. Rendering Engine => renderingEngine.lua)

## Rendering Engine
This engine contains functions for the basic things, like drawing an image, drawing a "mask" image, playing sound effects (I might make another engine to do w/ sound) and tweening opacity, colours & position.
The functions in this engine are:
* `clearGraphics()` - remove all currently loaded assets
* `genericColourTween()` - tweens the colour of an object
* `genericPosTween()` - tweens the position of an object
* `genericOpacityTween()` - tweens the opacity of an object
* `batchGenericOpacityTween()` - tweens the opacity of multiple objects
* `playSFX()` - plays a specified sound effect (from the sfx folder)
* `renderImg()` - renders an image
* `renderMaskImg()` - renders a frame with an image inside - useful for "masking"
* `renderImgInBounds()` - renders an image within a certain rectangle - sprite sheets
* `batchRenderFromSameLinkInBounds()` - renders multiple images within different rectangles - sprite sheets
* `createElemFromBatchImgs()` - create a frame from multiple images
* `drawHighlightBox()` - draws a white box that is half transparent (0.5)

Some of these functions are used in gameEngine.lua, but also in main.lua

## Game Engine
This engine has more complex rendering. This includes things like text boxes and text itself, and it will include more as time goes on and the engines will be able to do more and more things.
The functions in this engine are:
* ``
* ``