The *Amstrad PC* application code and [API](Features#api) were designed with custom extensions in mind

This page highlights a few probable extensions



## Menu actions

To add a new menu action, follow these steps

1. Implement the action as a subclass of [AmstradPcAction](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradPcAction.java)
2. Provide a reference to the action from within [AmstradPcActions](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradPcActions.java)
3. Add the action to a menu from within the [AmstradPcMenuMaker](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/menu/maker/AmstradMenuMaker.java)

Examples
- [PowerOffAction](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/PowerOffAction.java)
- [AmstradSystemColorsDisplayAction](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/action/AmstradSystemColorsDisplayAction.java)



## Custom displays

![Amstrad colors viewer](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Colors.png)

To add a custom display rendered in Java code, follow these steps

1. Implement the display as a class that implements [AmstradAlternativeDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/source/AmstradAlternativeDisplaySource.java) or for convenience, extend from one of its (abstract) subclasses
    - By extending [AmstradWindowDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/source/AmstradWindowDisplaySource.java), some common UI elements are available for example a title bar featuring a *refresh* and a *close* button. The abstract class also provides some convenience rendering methods, including modal windows
    - By extending [AmstradEmulatedDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/source/AmstradEmulatedDisplaySource.java) (such as `AmstradWindowDisplaySource`), one can emulate drawing operations in the traditional Basic graphics language so the look is consistent with the native *Amstrad PC* screen. This is achieved using an instance of [AmstradDisplayCanvas](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/AmstradDisplayCanvas.java) that is passed for example in the abstract method `renderContent(AmstradDisplayCanvas canvas)`
2. Show (open) the display using the method `swapDisplaySource(AmstradAlternativeDisplaySource displaySource)` from [AmstradMonitor](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/AmstradMonitor.java), passing an instance of the display as the argument
    - This could be triggered from a [custom menu action](#menu-actions) for example
3. Hide (close) the display using the method `resetDisplaySource()` from [AmstradMonitor](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/AmstradMonitor.java)
    - This could be triggered from the same [custom menu action](#menu-actions)
    - Clicking the display's *close* button will by default invoke `resetDisplaySource()`

Examples
- [AmstradSystemColorsDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/colors/AmstradSystemColorsDisplaySource.java)
- [BasicMemoryDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/memory/BasicMemoryDisplaySource.java)
- [BasicSymbolsDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/symbols/BasicSymbolsDisplaySource.java)




## Custom display overlays

A *display overlay* is rendered on top of the display and may indicate a certain state or actions taking place. Example overlays are the *pause* or the *auto-type* indicator shown near the border of the monitor

> Display overlays are always rendered on top of the display but underneath the monitor mask

To add a custom display overlay, follow these steps

1. Create a class for the overlay implementing the [AmstradDisplayOverlay](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/AmstradDisplayOverlay.java) interface
2. Add an instance of the overlay to the stack of overlays in the method `createDisplayOverlay(AmstradPc amstradPc)` of [AmstradFactory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradFactory.java)

Example
- [PauseDisplayOverlay](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/overlay/PauseDisplayOverlay.java)




## Program browsers

To add a new (style of) [program browser](Features#program-browser), follow these steps

1. Implement the browser as a subclass of [AmstradProgramBrowser](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/browser/AmstradProgramBrowser.java)
    - The constructor takes a reference to an [AmstradProgramRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/AmstradProgramRepository.java)
2. Implement the browser UI
    - The browser UI is returned from the abstract method `createDisplaySource()` as an instance of [ProgramBrowserDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/browser/ProgramBrowserDisplaySource.java), which extends [AmstradAlternativeDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/display/source/AmstradAlternativeDisplaySource.java) (see also [custom displays](#custom-displays))
    - Upon *loading* a program, the method `fireProgramLoaded(AmstradProgram program)` must be invoked on the browser instance
    - Upon *running* a program, the method `fireProgramRun(AmstradProgram program)` must be invoked on the browser instance
3. Add an enum value for the new browser to [AmstradProgramBrowserStyle](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/browser/AmstradProgramBrowserStyle.java)
4. Return an instance of the browser for the new `AmstradProgramBrowserStyle` value in the method `createProgramBrowser(AmstradPc amstradPc)` of [AmstradFactory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradFactory.java)

Example
- [ClassicAmstradProgramBrowser](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/browser/impl/ClassicAmstradProgramBrowser.java) having browser UI [ClassicProgramBrowserDisplaySource](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/gui/browser/classic/ClassicProgramBrowserDisplaySource.java)




## Program repositories

The [AmstradProgramBrowser](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/browser/AmstradProgramBrowser.java) references an instance of [AmstradProgramRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/AmstradProgramRepository.java) that provides the browser with a collection of programs organized in some hierarchy (see [program repository](Program-repository))

The default repository implementation [BasicProgramFileRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/file/BasicProgramFileRepository.java) returns a collection of Basic source code files (`.bas`) or Basic byte code files (`.bin`) that are stored as files on the local file system

> Note that the *Amstrad Pc* also supports loading and saving of [snapshot files](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradPcSnapshotFile.java) (`.sna` or `.snz`) via the menu but not via the browser


To create a new repository, follow these steps

1. Implement the repository as a subclass of [AmstradProgramRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/AmstradProgramRepository.java)
    - One essential method to implement is the `AmstradProgramRepository.FolderNode.listChildNodes()` as it defines the hierarchy and listing of programs
    - Another essential method to implement is the `AmstradProgramRepository.ProgramNode.readProgram()` which returns an instance of [AmstradProgram](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradProgram.java) which has the correct [AmstradProgramType](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradProgramType.java)
    - For file-based repositories, it will be easiest to extend from [FileBasedAmstradProgramRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/file/FileBasedAmstradProgramRepository.java) and implement the method `createProgram(...)` to return an instance of [AmstradProgramStoredInFile](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradProgramStoredInFile.java). To allow a proper recognition of the program file's *payload* (as either text or binary), add an enum value to [AmstradFileType](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradFileType.java) matching the programs' file extension
2. Return an instance of the repository in the method `createProgramRepository()` of [AmstradFactory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradFactory.java)


To support a different type of program, follow these steps

> Note that extending support to a different type of program represents a more fundamental work

1. Add an enum value for the new *program type* to [AmstradProgramType](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradProgramType.java)

2. To support the `load` and `run` operations in the [program browser](Features#program-browser), implement a new *program loader* as a subclass of [AmstradProgramLoader](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/load/AmstradProgramLoader.java)
    - The responsibility of the `AmstradProgramLoader` is to load an instance of `AmstradProgram` (of the new *program type*) into the `AmstradPc` via the method `loadProgramIntoAmstradPc(...)`
    - This may likely require an extension to the API of [AmstradPc](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/AmstradPc.java)
3. To support the `run` operation in the program browser, the new *program loader* creates and returns an instance of a subclass of [AmstradProgramRuntime](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/load/AmstradProgramRuntime.java)
    - The responsibility of the `AmstradProgramRuntime` is to run an already loaded `AmstradProgram` (of the new *program type*) via the method `doRun(...)`
4. Return an instance of the new *program loader* in the method `createLoaderFor(AmstradProgram program, AmstradPc amstradPc)` of the [AmstradProgramLoaderFactory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/load/AmstradProgramLoaderFactory.java) as per the *program type* of the argument `program`


Examples
- [BasicProgramFileRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/file/BasicProgramFileRepository.java)
- [AmstradBasicProgramFile](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/AmstradBasicProgramFile.java)
- [BasicProgramLoader](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/load/basic/BasicProgramLoader.java)
- [BasicProgramRuntime](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/load/basic/BasicProgramRuntime.java)
