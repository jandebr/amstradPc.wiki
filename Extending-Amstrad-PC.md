The *Amstrad PC* application design and [API](Features#api) were designed to allow for custom extensions

This page highlights a few probable extensions



## Menu actions

To add a new menu action, follow these steps

1. Implement the action as a subclass of [AmstradPcAction](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradPcAction.java)
2. Provide a reference to the action from within [AmstradPcActions](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradPcActions.java)
3. Add the action to a menu via the [AmstradPcMenuMaker](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradPcMenuMaker.java)

Learn by example: [QuitAction](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/QuitAction.java)




## Customizable displays

Example screenshot color palette



## Program repositories

Program repository subclassing
AmstradProgram subclassing
Loader subclassing
Runtime subclassing
