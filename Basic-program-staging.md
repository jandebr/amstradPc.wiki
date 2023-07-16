When a Basic program is `run` from the [program browser](Features#program-browser), it is *staged* by default (see [disabling staging](#disabling-staging) below)

*Staging* allows for a more seamless program run experience

- When a program ends, instead of entering the Basic prompt, one returns to the program browser
    > One can still go back to the Basic prompt using the `Return` menu option, except in [kiosk mode](Run-modes#kiosk-mode) where this option is not available
- When a program contains IO instructions, they are implemented against the native file system. No disc images or disc setup are needed



## How it works

*Staging* works by source code manipulation

For this reason, it only works on `.bas` Locomotive Basic 1.0 source code programs  (or `.bin` binary code programs)

> A starting point for the implementation of the mechanism is the Java class (StagedBasicProgramLoader)[https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/load/basic/staged/StagedBasicProgramLoader.java]

> The implementation is based on a communication between Java runtime and Basic runtime using [memory traps](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/memory/AmstradMemoryTrap.java) and direct Basic [variable access](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/locomotive/LocomotiveBasicVariableSpace.java)

> Staging is carried over to chain-merged programs, making it quite sophisticated



## IO instructions



## Disabling staging

- Load

- Per program setting

- Global setting


See [javacpc.ini settings](Config-javacpc.ini#basic-program-staging)



(not) Supported IO instructions

List of custom error codes and their possible resolutions
