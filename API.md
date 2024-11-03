The *Amstrad PC* comes with a clean and modular API, which makes it easier and more stable to integrate in other Java applications

The API allows programmatic control and operation

Below are some example code snippets

Every *Amstrad PC* menu action is supported via the API and both are kept in sync with the internal state of the *Amstrad PC*
> In future versions, more menu options from *JavaCPC* may become available in the *Amstrad PC* and the API




## Javadocs

For full details of the API, one can consult the Javadocs

To generate the (public) Javadoc for *Amstrad PC*, follow these steps

1. Obtain source code from [github](https://github.com/jandebr/amstradPc)
2. Generate Javadoc with Ant `ant -buildfile ant-javadoc.xml `, which produces `docs/javadoc`
3. Open `docs/javadoc/index.html` in a browser




## Getting started

A good starting point for discovering the API is the (abstract) class [AmstradPc](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/AmstradPc.java) and then onwards to its devices

The API is modular in that an instance of `AmstradPc` references several device instances, having their own API and *Listener* interface. See for example [AmstradKeyboard](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/keyboard/AmstradKeyboard.java), [AmstradMonitor](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/monitor/AmstradMonitor.java), [AmstradMemory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/memory/AmstradMemory.java), [AmstradAudio](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/audio/AmstradAudio.java), [AmstradJoystick](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/joystick/AmstradJoystick.java) and [AmstradTape](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/tape/AmstradTape.java)

Also of interest is the (singleton) class [AmstradFactory](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradFactory.java). The `AmstradFactory` has helper functions to create things, but also provides a reference to the (singleton) [AmstradContext](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradContext.java). The `AmstradContext` provides global information such as the [run mode](Run-modes) (as [AmstradSystem](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/system/AmstradSystem.java)), the [user settings](Config-javacpc.ini) (as [AmstradSettings](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/AmstradSettings.java)) or the [program browser](Features#program-browser) associated to an `AmstradPc` (as [AmstradProgramBrowser](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/program/browser/AmstradProgramBrowser.java))

![AmstradPc class diagram](https://github.com/jandebr/amstradPc/blob/main/docs/AmstradPc-class-diagram.png)




## Code examples

### Creating and starting an AmstradPc

Used outside the context of an `AmstradSystem`, an `AmstradPc` can be easily created using `AmstradFactory`

In this case however, there is no menu bar by default
> One could create a custom [AmstradMenuBar](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/pc/menu/AmstradMenuBar.java) and install it via `amstradMenuBar.install()`

```java
AmstradPc amstradPc = AmstradFactory.getInstance().createAmstradPc();
amstradPc.displayInFrame(true);
amstradPc.start();
```

Alternatively, a higher-level `AmstradSystem` can be setup that takes care of creating and configuring an `AmstradPc`, as well as installing a menu bar and popup menus for the different screens. The below example code forces the [desktop mode](Run-modes#desktop-mode)

```java
AmstradContext context = AmstradFactory.getInstance().getAmstradContext();
context.getUserSettings().set(AmstradContext.SETTING_AMSTRAD_SYSTEM, "DESKTOP");
AmstradSystem system = context.setupAmstradSystem();
system.launch();
AmstradPc amstradPc = system.getAmstradPc();
```


### Adding a listener

Listeners can be attached to `AmstradPc` and any of its devices. The example below illustrates the concept for `AmstradMonitor`
> Most *Listener* interfaces come with a similarly named *Adapter* abstract class, which implements the interface and allows easy subclassing to override only the methods of interest

```java
amstradPc.getMonitor().addMonitorListener(new MyMonitorListener());

private static class MyMonitorListener extends AmstradMonitorAdapter {

	@Override
	public void amstradMonitorModeChanged(AmstradMonitor monitor) {
		if (AmstradMonitorMode.COLOR.equals(monitor.getMode())) {
			System.out.println("Monitor switched to color");
		}
	}
	
}
```


### Loading a Basic program

Using a convenience API from device `AmstradTape`

```java
try {
	amstradPc.getTape().loadSourceCodeFromFile(new File("test.bas"));
} catch (IOException e) {
	// failed to read file
} catch (BasicException e) {
	// failed to parse or compile source code
}
```

Alternatively, using an `AmstradProgramLoader`

```java
AmstradProgram program = AmstradFactory.getInstance().createBasicProgram(new File("test.bas"));
AmstradProgramLoader loader = AmstradProgramLoaderFactory.getInstance().createLoaderFor(program, amstradPc);
try {
	loader.load(program);
} catch (AmstradProgramException e) {
	// failed to load the program
}
```

Alternatively, using the `BasicRuntime`

```java
try {
    CharSequence source = IOUtils.readTextFileContents(new File("test.bas"));
    BasicSourceCode sourceCode = new LocomotiveBasicSourceCode(source);
    amstradPc.getBasicRuntime().load(sourceCode);
} catch (IOException e) {
    // failed to read file
} catch (BasicException e) {
    // failed to parse or compile source code
}
```


### Running a Basic program

When previously loaded into Basic memory

```java
amstradPc.getBasicRuntime().run();
```

When not already loaded, using a convenience API from `AmstradPc`

```java
AmstradProgram program = AmstradFactory.getInstance().createBasicProgram(new File("test.bas"));
try {
	amstradPc.launch(program);
} catch (AmstradProgramException e) {
	// failed to load or run the program
}
```

Alternatively when not already loaded, using an `AmstradProgramLoader`

```java
AmstradProgram program = AmstradFactory.getInstance().createBasicProgram(new File("test.bas"));
AmstradProgramLoader loader = AmstradProgramLoaderFactory.getInstance().createLoaderFor(program, amstradPc);
try {
	AmstradProgramRuntime rt = loader.load(program);
	rt.run();
} catch (AmstradProgramException e) {
	// failed to load or run the program
}
```


### Pausing and resuming an AmstradPc

```java
amstradPc.pause();
// wait for something
amstradPc.resume();
```


### Terminating an AmstradPc

Using a convenience API from `AmstradContext`, which ensures recently modified settings are persisted and which terminates the `AmstradSystem`, if any

```java
AmstradContext context = AmstradFactory.getInstance().getAmstradContext();
context.powerOff(amstradPc);
```

Alternatively, without an `AmstradSystem` one could terminate the `AmstradPc` directly

```java
amstradPc.terminate();
```




## Basic Runtime

An instance of `AmstradPc` references an (abstract) [BasicRuntime](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/BasicRuntime.java). The `BasicRuntime` is the API interface to the *Basic runtime environment*. Via this interface, Basic programs can be fast-loaded into Basic memory or exported from Basic memory. It also provides a reference to a [BasicCompiler](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/BasicCompiler.java) and [BasicDecompiler](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/BasicDecompiler.java) for the [BasicLanguage](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/BasicLanguage.java) of the *Basic runtime environment*

For the time being, there is a single implementation [LocomotiveBasicRuntime](https://github.com/jandebr/amstradPc/blob/main/src/org/maia/amstrad/basic/locomotive/LocomotiveBasicRuntime.java) supporting *Locomotive Basic 1.0*

The Basic support in *Amstrad PC* can be used "standalone" by other Java applications, so outside the context of an `AmstradPc` instance

Below are some code examples featuring the use of a Basic compiler, decompiler and parser


### Basic compiler

```java
BasicCompiler compiler = new LocomotiveBasicCompiler();
try {
    CharSequence source = IOUtils.readTextFileContents(new File("test.bas"));
    BasicSourceCode sourceCode = new LocomotiveBasicSourceCode(source);
    BasicByteCode byteCode = compiler.compile(sourceCode);
} catch (IOException e) {
    // failed to read file
} catch (BasicException e) {
    // failed to parse or compile source code
}
```


### Basic decompiler

```java
BasicDecompiler decompiler = new LocomotiveBasicDecompiler();
try {
    byte[] bytes = IOUtils.readBinaryFileContents(new File("test.bin"));
    BasicByteCode byteCode = new LocomotiveBasicByteCode(bytes);
    BasicSourceCode sourceCode = decompiler.decompile(byteCode);
} catch (IOException e) {
    // failed to read file
} catch (BasicException e) {
    // failed to decompile
}
```


### Basic parser

```java
LocomotiveBasicSourceTokenFactory stf = LocomotiveBasicSourceTokenFactory.getInstance();
try {
    BasicKeywordToken END = stf.createBasicKeyword("END");
    BasicKeywordToken GOTO = stf.createBasicKeyword("GOTO");
    CharSequence source = IOUtils.readTextFileContents(new File("test.bas"));
    BasicSourceCode sourceCode = new LocomotiveBasicSourceCode(source);
    for (BasicSourceCodeLine line : sourceCode) {
        BasicSourceTokenSequence sequence = line.parse();
        // Replace END with GOTO 250
        int i = sequence.getFirstIndexOf(END);
        while (i >= 0) {
            sequence.replace(i, GOTO, stf.createLiteral(" "), stf.createLineNumberReference(250));
            i = sequence.getNextIndexOf(END, i + 3);
        }
        // Replace line in source code with updated sequence
        if (sequence.isModified()) {
            String sequenceCode = sequence.getSourceCode();
            sourceCode.addLine(new LocomotiveBasicSourceCodeLine(sequenceCode));
        }
    }
} catch (IOException e) {
    // failed to read file
} catch (BasicException e) {
    // failed to parse
}
```
