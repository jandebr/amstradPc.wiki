When a Basic program is `run` from the [program browser](Features#program-browser), it is *staged* by default (see [disabling staging](#disabling-staging) below)

*Staging* allows for a more seamless program run experience

- When a program ends, instead of entering the Basic prompt, one returns to the program browser
    > In the program browser, one can still go back to the Basic prompt using the `Return` menu option, except in [kiosk mode](Run-modes#kiosk-mode) where this option is not available
- When a program contains IO instructions, they are implemented against the native file system. No disc images or disc setups are needed (see [Basic IO](#basic-io) below)



## How it works

*Staging* works by source code manipulation

For this reason, it only works on Locomotive Basic 1.0 source code programs (`.bas` or their binary equivalents `.bin`)

A starting point for the implementation of the mechanism is the Java class [StagedBasicProgramLoader](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/load/basic/staged/StagedBasicProgramLoader.java). The implementation is based on a communication between the Java runtime and the Basic runtime using [memory traps](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/memory/AmstradMemoryTrap.java) (involving `POKE` and `PEEK`) and direct access to [Basic variables](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/locomotive/LocomotiveBasicVariableSpace.java)

Staging extends to other programs via `CHAIN MERGE`, `CHAIN` or `RUN` instructions

All this works under the hood. An end user never gets to see the manipulated source code. This is realized by

- Disabling `save` menu actions while the program is run
- Automatically loading the original source code as soon as the program ends (including `Break` interrupt by the user)



## Basic IO

An important objective of *Amstrad PC* was to eliminate the need for making disc images (for example `.dsc` or `.dsk`). Instead, Basic programs are hosted as individual files on the *native file system* and disc IO operations are implemented against that same file system


### Resolving filenames

Basic programs can reference filenames via some *IO instructions*. For example

```
100 OPENOUT "!highscores"
```

The filename `highscores` then is resolved to a *file* on the native file system as follows

- When the [program metadata](Program-metadata)
    ```
    FILEREFS[highscores]: highscores.txt
    ```




### Supported IO instructions


### Unsupported IO instructions

SAVE
MERGE



The following IO instructions are supported in *staging* and 




## Disabling staging

- Load

- Per program setting

- Global setting


See [javacpc.ini settings](Config-javacpc.ini#basic-program-staging)



(not) Supported IO instructions

List of custom error codes and their possible resolutions
