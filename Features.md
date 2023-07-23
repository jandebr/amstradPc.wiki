This page highlights a selection of *Amstrad PC* features


## Program Browser

![Integrated program browser](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Program-Browser-Menu.png)

The integrated *program browser* is designed to navigate through a collection (*repository*) of programs, inspect programs before loading or running. For more details see [program repository](Program-repository) and [program metadata](Program-metadata)

The browser can be accessed at any time by pressing `Ctrl-B` (also available from the `File` or popup menu). When starting *Amstrad PC* in [kiosk mode](Run-modes#kiosk-mode), the browser shows up as the home screen

To configure the browser, enter the *browser setup* panel by pressing `Ctrl+Shift-B` (also available from the `File` or popup menu). Most importantly this is where you can set the *home folder* for the program collection. You can also choose an alternate navigation by nested facets (as opposed to nested folders) and filter by search

![Program browser setup](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Program-Browser-Setup.png)

To navigate in the browser, use the keyboard
- `Arrow keys` to go up, down, left and right
- `Page Up` to quickly go up a list
- `Page Down` to quickly go down a list
- `Home` to jump to the start of a list
- `End` to jump to the end of a list
- `Enter` to go inside or confirm
- `Esc` to go back or close a modal window

There is a top-left *home* button that takes you back to the *home folder*
> As a side effect, any program caches are cleared so edits to the [program metadata](Program-metadata) or underlying file system will be effective

To exit the browser, click its top-right *close* button or press `Esc`
> In [kiosk mode](Run-modes#kiosk-mode), one cannot (accidentally) `Esc` the browser but clicking its *close* button terminates the *Amstrad PC*

When navigating to a program and pressing `Enter`, a *program menu* pops up that lists a number of options. Options may be either disabled or not shown when not available

- `Run` Loads the program and immediately runs it
- `Return` Takes you back to the *Basic prompt* following an ended program run. Not available in [kiosk mode](Run-modes#kiosk-mode)
- `Load` Loads the program and takes you to the *Basic prompt* where you can inspect and modify the source code, save it and run it (without [staging](Basic-program-staging)). Not available in [kiosk mode](Run-modes#kiosk-mode)
- `Info` Shows the program information as per the available [program metadata](Program-metadata)
- `Images` Shows the program images as per the available [program metadata](Program-metadata)
- `File refs` Opens a utility that lists all file references detected in the program's source code and indicates which of those are (not) linked in the [program metadata](Program-metadata). Not available in [kiosk mode](Run-modes#kiosk-mode)
- `Close` Closes the program menu




## Run modes

The *Amstrad PC* can be launched in so-called *run modes*. A *run mode* fits a specific purpose and comes with a corresponding look & feel

For example, the [kiosk mode](Run-modes#kiosk-mode) is designed for just playing a collection of programs

For more information, see the [run modes](Run-modes) documentation




## API

javadoc


### Locomotive Basic

BasicRuntime

Basic parser

Basic compiler

Basic decompiler



### Customizable displays




## Basic file IO

About [staging programs](Basic-program-staging)




## Java console
