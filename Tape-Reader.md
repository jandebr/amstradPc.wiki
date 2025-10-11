The *Amstrad Tape Reader* is a software that restores Amstrad Basic source code from tape recordings (WAV files)


## Screenshots
Configuration screen
![screenshot](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-TapeReader-Configure.png)

Results screen, featuring *Amstrad PC* for code emulation
![screenshot](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-TapeReader-Emulator.png)

Code inspection, tracing source code to byte code to audio samples
![screenshot](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-TapeReader-Code-Inspection.png)

Integrated code and metadata editor
![screenshot](https://github.com/jandebr/amstradPc/blob/main/resources/images/amstradpc/AmstradPC-TapeReader-Code-Editor.png)


## WAV file assumptions
* Single audio channel (**mono track**)
* The audio sample size is **16-bit**
    * stored as 2's-complement signed integers, ranging from -32768 to 32767
    * byte ordering is little-endian

    
## Getting started

Follow these steps to start using *Amstrad Tape Reader*

1. Download the project sources from [github](https://github.com/jandebr/amstradPc)
2. From the parent directory, run `java -Xmx1024m -Djava.library.path=system/jinput -jar deploy/amstradPc.jar org.maia.amstrad.tape.TapeReaderMain`
