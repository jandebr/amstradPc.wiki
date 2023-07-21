An *Amstrad program* can be described and documented via a companion file called `Amstrad MetaData` file (`.amd`)

The location and name of the file is as follows

- If every program has its own folder, the filename can be chosen but must end with `.amd`
- If multiple programs are in one folder, the filename must equal the program's filename but end with `.amd`. For example, for a program `pac-man.bas`, the corresponding metadata file is `pac-man.amd`

The file is a plain text file that follows the Java [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) `key: value` line format



## Example metadata file

Below is the example contents of a metadata file named `pac-man.amd`

An explanation of the metadata is given [below](#list-of-metadata)

```
TYPE: LOCOMOTIVE BASIC PROGRAM
NAME: < PAC-MAN >
AUTHOR: Jan De Beer
YEAR: 1994
TAPE: TDK-1 (A)
BLOCKS: 6
MONITOR: GREEN
DESCRIPTION: The legendary PAC-MAN game\nEarn points by eating. Be the quickest to reach 2000 points
AUTHORING: Original game\nFeatures a single maze\nContains some minor bugs
CONTROLS[1]HEADING: Main menu
CONTROLS[1]KEY: \u00F1 (numpad 2)
CONTROLS[1]DESCRIPTION: Next option
CONTROLS[2]KEY: \u00E9 (numpad 5)
CONTROLS[2]DESCRIPTION: Enter option
CONTROLS[3]HEADING: Change name
CONTROLS[3]KEY: \u00F3 (numpad 6)
CONTROLS[3]DESCRIPTION: Scroll next letter
CONTROLS[4]KEY: \u00F2 (numpad 4)
CONTROLS[4]DESCRIPTION: Scroll previous letter
CONTROLS[5]KEY: \u00E9 (numpad 5)
CONTROLS[5]DESCRIPTION: Confirm letter\nPad with spaces to fill the entire name field
CONTROLS[6]KEY: \u00F0 (numpad 8)
CONTROLS[6]DESCRIPTION: Go back one letter
CONTROLS[7]HEADING: Pac-man
CONTROLS[7]KEY: \u00F0 (numpad 8)
CONTROLS[7]DESCRIPTION: Move up
CONTROLS[8]KEY: \u00F1 (numpad 2)
CONTROLS[8]DESCRIPTION: Move down
CONTROLS[9]KEY: \u00F2 (numpad 4)
CONTROLS[9]DESCRIPTION: Move left
CONTROLS[10]KEY: \u00F3 (numpad 6)
CONTROLS[10]DESCRIPTION: Move right
CONTROLS[11]KEY: \u00E9 (numpad 5)
CONTROLS[11]DESCRIPTION: Pause/resume game
IMAGES[1]FILEREF: screenshot1.png
IMAGES[1]CAPTION: Title screen
IMAGES[2]FILEREF: screenshot2.png
IMAGES[2]CAPTION: Main menu
IMAGES[3]FILEREF: screenshot3.png
IMAGES[3]CAPTION: Maze
COVERIMAGE: cover.png
FILEREFS[highscores]: highscores.txt
FILEREFS[]: pac-man2.bas DESCRIBED BY pac-man2.amd
```

For illustration, a visual representation of (parts of) this file in the [program browser](Features#program-browser)

![Program info](https://github.com/jandebr/amstradPc/blob/main/docs/wiki/Program-metadata.png)




## List of metadata

All metadata is informational and optional except for any `FILEREFS` when needed to support [Basic IO](Basic-program-staging#basic-io) instructions

- `TYPE` The type of program. For now only a single value is supported "*LOCOMOTIVE BASIC PROGRAM*"
- `NAME` The original name of the program used for display. May be different than the filename, for example as the file system may not allow certain characters in filenames




## Usages

The metadata information is used on several places in the *Amstrad PC*

In the [program browser](Features#program-browser) this information can be accessed

- Under the `Info` menu option
- Under the `Images` menu option
- Under the `File refs` menu option

When a program is run, pressing "F1" pauses the game and opens up the same `Info` panel, where for example the controls are listed

![Program browser](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Program-Browser-Info.png)
