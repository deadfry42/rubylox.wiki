# Engines
Engines are a way to keep code consistent and make it easier to develop games. If you have a good engine, you can build a good game ontop of that. Engines are instrumental in a way that makes it so the game can run something and the ROM is usually just to make something you can actually play. There are a few 'engines' in this game, but the way this game handles 'engines' is by offloading functions & rbxsignals to other module scripts, so the main script can use that code to create menus, gameplay & such.

As of writing, there are 4 engines (may change):
* Rendering Engine (Basic Rendering & tweening & sounds for some reason)
* Game Engine (More complex rendering of more complex things)
* Saving Engine (Everything to do with save data, but not saving the data. Just pulling data from the save file)
* Scene Engine (Swapping from one screen to another, eg. title screen to menu screen)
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
* `playCry()` - plays a specified sound effect (from the cries folder)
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
* `drawText()` - draws text
* `drawScrollingText()` - draws text that has a time delay between rendering each letter
* `createMenuBox()` - creates a menu box with a specific text box image
* `dialogueBox()` - creates a dialogue box with text which wipes all inputs and focuses on the txtbox
* `dialogueBoxNoInp()` - creates a dialogue box which doesn't allow any inputs, still clears inputs though.
* `dialogueBoxWPrewrittenText()` - creates a dialogue box which has text that is instantly written. Eats inputs.

## Saving Engine
This engine as of now only supports pulling from save data, save data of which doesn't exist yet. I've tested it by adding some dummy save data and it works, but as of now it is resorting to default values. There are only 2 functions, and both are used in the code.

I plan to make functions to actually save data, but as of now it is not. The actual saving and loading will be offloaded to a server script, which will use `datastore` to save data. The save function I plan to add would actually just add data to a folder in the player (which would be loaded by aforementioned server script) and when the player leaves, it is stored in datastore. This would result in the same as the actual game, but it just sends less request to Roblox's servers, which would prevent rate limiting and such.

The functions in this engine are:
* `checkForSave()` - checks if a save exists by checking for the save folder, the save children amount, and the trainer data children amount. Returns a boolean.
* `pullFromSaveData()` - pulls a value from save data, and if it does not exist, it will resort to a value that the function requires. If that resort value is not given, it defaults to '0'.

## Scene Engine
This engine is used to swap from one screen to another (eg. from the title screen to the menu screen) and it is used to start the game. Once the game boots, it runs `scenes.openscene(PreGame.CreditsBoot)` and brings you to the credits, and then it "plays" the first cutscene and lets you skip to the title screen, but also can lead to the second one and so on and so on.

My point is that this engine is necessary to load the different sections of the game.

The functions in this engine are:
* `openscene()` - swap from one scene to another. Does not clear anything, this has to be done by the scene that is calling the function.

## Input Engine
This is one of the more interesting engines. Sure, UserInputService is useful in which it works, putting a whole bunch of those into the main script is not practical, considering that if you disconnect a rbxsignal, and reconnect it, it runs twice. My solution was to offload all inputs to another engine, which would still use UserInputService, but instead it would put functions into a table and when a button is pressed it would check all of the functions it needs to run when a certain button is pressed, and then runs it. This is a perfect solution and it looks clean in the code.

The functions in this engine are:
* `assignKeyToFunc()` - add a function to the function look up table under an id and a key.
* `wipeFuncsInKey()` - removes all functions in a certain key.
* `wipeFuncByIdInKey()` - removes a certain function in a certain key.
* `wipeAllFuncs()` - removes all functions in the function look up table
* `isKeyDown()` - checks for a key being down. Yes, I know UIS:IsKeyDown() exists (and this function uses it) but if I'm using an input engine, I might as well add it here, just to make it look consistent.