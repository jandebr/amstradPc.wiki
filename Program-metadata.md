Example contents of an `INFO.amd` file

|
```
TYPE: LOCOMOTIVE BASIC PROGRAM
NAME: < PAC-MAN >
AUTHOR: Jan De Beer
YEAR: 1994
TAPE: TDK-1 (A)
BLOCKS: 6
MONITOR: GREEN
DESCRIPTION: The legendary PAC-MAN game\nEarn points by eating. Be the quickest to reach 2000 points
AUTHORING: Original game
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
FILEREFS[maze2]: pac-man-maze2.bas DESCRIBED BY pac-man-maze2.amd
```
|second|

When rendered in the [program browser](Features#program-browser), it looks like this

![Program browser](https://github.com/jandebr/amstradPc/blob/main/screenshots/AmstradPC-Program-Browser-Info.png)

![Program info](https://github.com/jandebr/amstradPc/blob/main/docs/wiki/Program-metadata.png)
