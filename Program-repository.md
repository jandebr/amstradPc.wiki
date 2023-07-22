A *repository* is a collection of programs that can be accessed and browsed via the [program browser](Features#program-browser)

![Program browser](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Program-Browser.png)


## Basic program repository

The default implementation (see [BasicProgramFileRepository](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/file/BasicProgramFileRepository.java)) assumes a collection of Basic source code files (`.bas`) or Basic byte code files (`.bin`) that are stored as files on the local file system (see also [extension guide](Extending-Amstrad-PC#program-repositories))

The entry point for such a repository is a parent folder, also referred to as repository *root folder* or *home folder*

As for the subfolders, there is a choice between two different layouts


### Subfolder per program

In this layout, every program has its own subfolder. The subfolder contains at least the program's code file (`.bas` or `.bin`). Optionally, there can be companion files such as images and [metadata](Program-metadata)

Example file structure

- Games *(root)*
    - 01_Pirates
        - cover.png
        - info.amd
        - pirates.bas
        - screenshot.png
    - 02_Chess
        - chess.bas
        - chess-remastered.bas
        - cover.png
        - info.amd

This layout has a few advantages

- When detected by the *program browser*, it will be smart in representing subfolders as programs
- One can have a *remastered* version of the program's code in the subfolder. Its filename should contain the word `remastered` and end with `.bas` or `.bin`. When detected, the *program browser* will use this version in favor of the original version



### Shared subfolders

In this layout, multiple programs are placed inside the same subfolder

Example file structure

- Games *(root)*
    - chess.amd
    - chess.bas
    - chess-cover.png
    - pirates.amd
    - pirates.bas
    - pirates-cover.png
    - pirates-screenshot.png

