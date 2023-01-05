# SGUIMenuItems Class (Formats.cs)

This is the menu item class used in the gamemenu.res file, aka the one you see that says "text": "my text" etc.
It defines the menu buttons inside res files.

## SGUIMenuItems Properties

(string) text<br />
(int) order<br />
(string) command<br />
(bool) onlyOnMainMenu<br />
(bool) isDivider<br />
(MainMenuButton) assignedMainMenuButton

## SGUIMenuItems Use

I don't recommend using this by yourself, it is intended for use ONLY in the GUI_Stuff.cs file, for displaying the main menu.

# MainMenuButton Class (Formats.cs)

This is a class that is used as a way to create button entities, and can be assigned to a SGUIMenuItems.
This class handles actual button stuff, such as, hover, and click events.

## MainMenuButton Properties

(float) y<br />
(int) size<br />
(private) (bool) hasHoverSoundBeenMade<br />
(private) (bool) hasClickSoundBeenMade<br />
(private) (bool) hasHoverMouseCursorDisable

## MainMenuButton Functions

### bool Hover

Arguments:<br />
LoadedGame game<br />
(optional, default: true) bool doSound

Summary:<br />
Detects if the button is being hovered or not.

### bool Click

Arguments:<br />
LoadedGame game<br />
(optional, default: true) bool doSound

Summary:<br />
Detects if the mouse is clicking on the button or not.