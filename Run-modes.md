The *Amstrad PC* can be launched in so-called *run modes*

A *run mode* fits a specific use case and comes with a corresponding look & feel

The run mode is defined by the setting `mode` in the [javacpc.ini](Config-javacpc.ini) file. As such, it can be overridden at launch time using the system property `javacpc.mode`, for example `-Djavacpc.mode="DESKTOP"`


## Desktop mode

`mode=DESKTOP`

The *desktop* run mode starts windowed with the BASIC start prompt. From there, new programs can be created and existing programs can be loaded either via the menu or the integrated [program browser](Features#program-browser)

This run mode has full [Amstrad PC API](Features#api) support

![Desktop run mode](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Mode-Desktop.png)



## Discover mode

`mode=DISCOVER`

The *discover* run mode exclusively operates in fullscreen and starts in color in the [program browser](Features#program-browser). It is meant to run programs and play games, not to create or edit programs. Because it operates in fullscreen, there is no menu bar but a context menu that can be invoked either by right mouse click or by pressing `F2`

This run mode has full [Amstrad PC API](Features#api) support

![Discover run mode](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Mode-Discover.png)



## Poweron mode

`mode=POWERON`

The *poweron* run mode provides the experience of powering on a standalone *Amstrad PC* with a color monitor. It exclusively operates in fullscreen and starts with the BASIC start prompt. As with the *discover* mode, it is meant to run programs and play games, not to create or edit programs. The [program browser](Features#program-browser) and other options can be accessed from the context menu

This run mode has full [Amstrad PC API](Features#api) support

![Poweron run mode](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Mode-Poweron.png)



## GT65 Poweron mode

`mode=GT65POWERON`

The *GT65 poweron* run mode provides a similar experience to the *poweron* mode, except that it operates the green GT65 monitor

This run mode has full [Amstrad PC API](Features#api) support

![GT65 Poweron run mode](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Mode-GT65Poweron.png)



## Classic mode

`mode=CLASSIC`

The *classic* run mode starts windowed with the BASIC start prompt, much like the *default* mode. The look & feel however is true to the original *JavaCPC*. There is no context menu but there is the full-featured menu bar from *JavaCPC*

In this run mode, only partial [Amstrad PC API](Features#api) support is available

![Classic run mode](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Mode-Classic.png)
