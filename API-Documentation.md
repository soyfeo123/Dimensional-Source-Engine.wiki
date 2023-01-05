# API Documentation
Here you will find classes you can find in the DSE source code.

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