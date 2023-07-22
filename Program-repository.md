A *repository* is a collection of programs that can be accessed and browsed via the [program browser](Features#program-browser)


## Default

The [default implementation](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/repo/file/BasicProgramFileRepository.java) assumes Basic source code files (`.bas`) or Basic byte code files (`.bin`) that are stored as files on the local file system (see also [extension guide](Extending-Amstrad-PC#program-file-types))

The entry point for a repository is a parent folder, also referred to as repository *root folder* or *home folder*





## Folder layouts

There is a choice between two different folder layouts

### Separate subfolder layout

In this layout, every program has its own subfolder

When this layout is detected by the [program browser](Features#program-browser), it will be smart in representing the subfolder as being the program

Example file structure

- Games *(root)*
    - 01_Pirates
        - cover.png
        - info.amd
        - pirates.bas
        - screenshot.png
    - 02_Chess
        - chess.bas
        - cover.png
        - info.amd


### Shared subfolder layout

In this layout, multiple programs are placed in the same subfolder

Example file structure

- Games *(root)*
    - chess.bas
    - chess.amd
    - chess-cover.png
    - pirates.bas
    - pirates.amd
    - pirates-cover.png
    - pirates-screenshot.png

