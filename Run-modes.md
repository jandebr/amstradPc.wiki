The *Amstrad PC* can be launched in so-called *run modes*

A *run mode* fits a specific use case and comes with a corresponding look & feel

The run mode is defined by the setting `mode` in the [javacpc.ini](Config-javacpc.ini) file. As such, it can be overridden at launch time using the system property `javacpc.mode`, for example `-Djavacpc.mode="DESKTOP"`


## Desktop mode

`mode=DESKTOP`

The *desktop* run mode starts windowed with the BASIC start prompt. From there, new programs can be created and existing programs can be loaded either via the menu or the integrated [program browser](Features#program-browser)

This run mode has full [Amstrad PC API](Features#api) support

![Desktop run mode](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Mode-Desktop.png)



## Entertainment mode

`mode=ENTERTAINMENT`

The *entertainment* run mode exclusively operates in fullscreen and starts in color in the [program browser](Features#program-browser). It is meant to run programs and play games, not to create or edit programs. Because it operates in fullscreen, there is no menu bar but there is a context menu that can be invoked either by right mouse click or by pressing `Ctrl+F2` or the assigned `Joystick button`

This run mode has full [Amstrad PC API](Features#api) support

![Entertainment run mode](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Mode-Entertainment.png)



## JavaCPC mode

`mode=JAVACPC`

The *javacpc* run mode starts windowed with the BASIC start prompt, much like the *desktop* mode. The look & feel however is true to the original *JavaCPC*. There is no context menu but there is the full-featured menu bar from *JavaCPC*

In this run mode, only partial [Amstrad PC API](Features#api) support is available

![JavaCPC run mode](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-Mode-JavaCPC.png)
