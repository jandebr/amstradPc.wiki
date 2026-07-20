This page highlights a selection of *Amstrad PC* features


## Program Browser

The integrated *program browser* is designed to navigate through a collection (*repository*) of programs, inspect programs before loading or running. For more details see [program repository](Program-repository) and [program metadata](Program-metadata)

The browser can be accessed at any time by pressing `Ctrl-B` (also available from the `File` or popup menu). When starting *Amstrad PC* in [entertainment mode](Run-modes#entertainment-mode), the browser shows up as the home screen



### Classic browser

![Integrated program browser, classic style](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Program-Browser-Menu.png)

To navigate in the classic browser, the keyboard or `Joystick 0` can be used (see [joysticks](#joysticks))
- `Arrow keys` (or `Numpad` `8`, `2`, `4`, `6`) or the assigned `Joystick navigation` to go up, down, left and right
- `Page Up` to quickly go up a list
- `Page Down` to quickly go down a list
- `Home` to jump to the start of a list
- `End` to jump to the end of a list
- `Enter` (or `Numpad 5`) or the assigned `Joystick button` to open a *program menu* or choose an option in that menu
- `Esc` or the assigned `Joystick button` to go back or close a modal window

There is a top-left *home* button that takes you back to the *home folder*
> As a side effect, any program caches are cleared so edits to the [program metadata](Program-metadata) or underlying file system will be effective

To exit the browser, click its top-right *close* button or press `Esc`
> In [entertainment mode](Run-modes#entertainment-mode), one cannot (accidentally) `Esc` the browser but clicking its *close* button terminates the *Amstrad PC*

When navigating to a program and pressing `Enter`, a *program menu* pops up that lists a number of options. Options may be either disabled or not shown when not available

![Program menu](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Program-Menu.png)

- `Return` Takes you back to the *Basic prompt* following an ended program run. Not available in [entertainment mode](Run-modes#entertainment-mode)
- `Run` Loads the program and immediately runs it
- `Load` Loads the program and takes you to the *Basic prompt* where you can inspect and modify the source code, save it and run it (without [staging](Basic-program-staging)). Not available in [entertainment mode](Run-modes#entertainment-mode)
- `Info` Shows the program information as per the available [program metadata](Program-metadata)
- `Images` Shows the program images as per the available [program metadata](Program-metadata)
- `File refs` Opens a utility that lists all file references detected in the program's source code and indicates which of those are (not) linked in the [program metadata](Program-metadata). Not available in [entertainment mode](Run-modes#entertainment-mode)
- `Close` Closes the program menu

Instead of entering the *program menu*, there are keyboard shortcuts for some of the menu options (when available)
- `Ctrl+F1` for showing the program information
- `SPACE` for running the program



### Modern browser

![Integrated program browser, modern style](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Program-Browser-Modern.png)

The modern browser is most suited for browsing and playing programs in the [entertainment mode](Run-modes#entertainment-mode). It does not feature a `Load` or `File refs` option found in the classic browser.

Navigation in the modern browser is intuitive. Either the keyboard or the `Joystick 0` can be used (see [joysticks](#joysticks))



### Browser setup

To configure the browser, enter the *browser setup* panel by pressing `Ctrl+Shift-B` (also available from the `File` or popup menu). Most importantly this is where you can set the *home folder* for the program collection. You can also select a browser style (classic or modern), choose an alternate navigation by nested facets (as opposed to nested folders) and filter by search

![Program browser setup](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Program-Browser-Setup.png)




## Joysticks

*Amstrad PC* supports joysticks or gamepads on Windows, Linux and MacOS using the [JInput](https://github.com/jinput/jinput) library, including popular models such as Microsoft Xbox or Sony PlayStation

As with the original Amstrad, up to two joysticks can be attached. They are referred to as `Joystick 0` and `Joystick 1`. Both can be enabled and used for gaming, however the `Joystick 0` can also be used to navigate menus or for controlling the onscreen keyboard

The joysticks can be configured, independently enabled or disabled from the `Emulator` menu

![Joystick configuration](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Joystick-Configuration.png)




## Onscreen keyboard

*Amstrad PC* supports keyboard entry without requiring a physical keyboard but instead using the `Joystick 0` (see [joysticks](#joysticks)). An *onscreen keyboard* can be shown by pressing the assigned `keyboard` joystick button (or from the popup menu, or from the `Emulator` menu)

In fullscreen mode and depending on available space, the keyboard will be shown next to the monitor. Alternatively, the keyboard will be shown as a monitor display overlay

![Onscreen keyboard fullscreen](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Onscreen-Keyboard-Fullscreen.png)




## Viewers

In [desktop mode](Run-modes#desktop-mode), a number of viewers are available from the `Emulator` menu

Example viewers are
- `Amstrad Colors` Displays the native *Amstrad PC* color palette
- `Basic Memory 64K` Displays the Basic runtime's memory usage and custom variables
- `Basic Symbols` Displays the Basic symbols, both system-defined and custom symbols

![Amstrad colors viewer](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Colors.png)

![Basic memory viewer](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Basic-Memory.png)

![Basic symbols viewer](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Basic-Symbols.png)




## Run modes

The *Amstrad PC* can be launched in so-called *run modes*. A *run mode* fits a specific purpose and comes with a corresponding look & feel

For example, the [entertainment mode](Run-modes#entertainment-mode) is designed for playing a collection of programs

For more information, see the [run modes](Run-modes) documentation




## API

An important objective of *Amstrad PC* was to define a clean and modular API, which abstracts the concrete implementation and making it easier and more stable to integrate in other applications

Information and code examples can be found in the [API](API) documentation




## Basic file IO

Another important objective of *Amstrad PC* was to eliminate the need for making disc images (for example `.dsc` or `.dsk`). Instead, Basic programs are hosted as individual files on the *native file system* and disc IO operations are implemented against that same file system using the *staging* mechanism

For example, consider the following Basic code snippet

```basic
100 OPENOUT "!highscores"
110 FOR a%=1 TO NPLAYERS
120 PRINT #9, PLAYER$(a%), HIGHSCORE(a%)
130 NEXT a%
140 CLOSEOUT
```

When run, it results in a file `highscores.txt` on the *native file system* that has the following example contents

```
Jan
 140.0
Lucas
 120.0
Amber
 45.0
```

To find out how *staging* works and how it can be controlled, see [staging programs](Basic-program-staging)




## System Logs

For troubleshooting purposes, the logs from the *Amstrad PC* can be consulted via the *System Logs*

The *System Logs* can be accessed from the `Emulator` menu
> The logs are not available in for example the [entertainment mode](Run-modes#entertainment-mode) as it exposes internal details

![System Logs](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-System-Logs.png)
