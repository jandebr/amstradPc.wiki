The *Amstrad PC* application requires the `javacpc.ini` configuration file from *JavaCPC* (with some optional extensions)


## Syntax

The syntax of the `javacpc.ini` configuration file continues to follow the Java [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) `key = value` line format



## Specify the config file

By default, *Amstrad PC* will look for the file `javacpc.ini` in the *current user folder* of the Java VM. This can be overridden at startup by the system property `javacpc-ini-read` as follows
```
java -Djavacpc-ini-read="javacpc.ini" ...
```

By default, any *modifications* during the application run are in-memory only and not persisted back to the file. This can be overridden by explicitely specifying an *output configuration file* via the system property `javacpc-ini-write`. Typically, this will point to the same file so that changes during one application run are persisted and carried over to the next application run

```
java -Djavacpc-ini-read="javacpc.ini" -Djavacpc-ini-write="javacpc.ini" ...
```

> Note: The [distribution launcher](Distribute-using-getdown#run-a-distribution) follows this paradigm



## Startup overrides

One can override a configuration value in the startup command by setting a system property `javacpc.<key>=<value>`. For example, to start the *Amstrad PC* in [entertainment mode](Run-modes#entertainment-mode) with audio muted, one could use

```
java -Djavacpc-ini-read="javacpc.ini" -Djavacpc.mode="ENTERTAINMENT" -Djavacpc.audio="false" ...
```

To override the value only when the configuration file does not yet define a value for `key`, prepend the `value` with `??`. For example, to apply the classic browser style in [desktop mode](Run-modes#desktop-mode) when it has no style defined yet, one could use

```
java -Djavacpc-ini-read="javacpc.ini" -Djavacpc.program_browser.style.desktop="??classic" ...
```

> Note: Startup overrides also persist to the *output configuration file*, when defined



## Settings

Documented below are the settings (keys) that were added to support the extra [features](Features) of *Amstrad PC*. To remain backwards compatible with older versions of `javacpc.ini` (for instance older [client distributions](Distribute-using-getdown)), the application falls back on default values. Below, default values are presented between parenthesis following the setting key

> Note: Values that are file or folder paths can be either *absolute* or *relative*. When *relative* they are resolved against the *current user folder* of the Java VM



### General settings

Some general settings

- `mode` (*DESKTOP*) The [run mode](Run-modes) of the application as either "*DESKTOP*", "*ENTERTAINMENT*" or "*JAVACPC*". The value may also be specified in lowercase
- `console` (*true*) When *true*, logs are available from the [System Logs](Features#system-logs) window
- `console.file` (*""*) The path to the file where to output logs. When empty, logs are output on *stdout* and *stderr*
- `current_dir` (*.*) The path of the most recently used folder for loading and saving files. When empty or missing, defaults to the *current user folder*



### Performance settings

Settings to tweak the (display) performance

- `lowperformance` (*false*) When *true*, certain display features are disabled so to speed up the rendering process
- `lowperformance.allow_display_effect` (*false*) When *true*, the setting `display_effect` (monitor mask) can be toggled when `lowperformance` is set to *true*
- `lowperformance.allow_scanlines` (*false*) When *true*, the setting `scanlines` can be toggled when `lowperformance` is set to *true*
- `lowperformance.allow_bilinear` (*false*) When *true*, the setting `bilinear` can be toggled when `lowperformance` is set to *true*
- `images.cache_capacity` (*20*) The maximum number of images to keep in memory cache
- `display.booster` (*true*) When *true*, the display *vSync* rate is monitored for degradation (this happens on some systems for reasons yet unknown) and an attempt is made to restore it automatically
- `display.render.maxfps` (*50* ; *25* when `lowperformance` is *true*) The maximum display render rate, in frames per second
- `display.render.delegate` (*canvas*) The display render strategy, being either "*classic*", "*staged*" or "*canvas*". One can experiment with these alternative rendering strategies, which may trade off rendering quality for performance. Performance can be inspected by enabling *Onscreen system info* in the monitor settings

When `display.render.delegate` is *canvas*, the following settings apply
- `display.render.canvas.keyframe_interval` (*0*) The interval at which the entire frame is re-computed, in seconds. Normally this should not be needed and a value of 0 can be used to disable it
- `display.render.canvas.log` (*false*) When *true*, some rendering information is logged



### Program repository

Settings related to the [program repository](Program-repository) and how it is accessible from the [program browser](Features#program-browser)

- `program_repo.cache_capacity` (*50*) The maximum number of programs to keep in memory cache
- `program_repo.file.dir` (*.*) The path of the root folder of the program repository. When empty or missing, defaults to the *current user folder*
- `program_repo.file.dir-managed` (*""*) The path of the root folder of the program repository that is managed via the [distribution](Distribute-using-getdown). The application prohibits users from saving or updating files inside this folder, as these would get overridden upon the next distribution update. An empty value denotes there is no managed repository
- `program_repo.file.dir-managed.cleanup.enable` (*true*) When *true*, obsolete files and folders from previous [distributions](Distribute-using-getdown) will be removed at startup. When *false* this is skipped
- `program_repo.rename.hide_seqnr` (*true*) When *true*, the repository item display order can be controlled via sequence numbers in the item names that remain hidden from view. See [program repository](Program-repository#order-of-items) for details. When *false*, the literal file or folder names are displayed, ordered lexicographically
- `program_repo.search.by_name` (*false*) When *true*, the program browser will display only those programs whose name (partially) matches `program_repo.search.string`. When *false* no name filter is applied
- `program_repo.search.string` (*""*) The search string used when filtering programs
- `program_repo.facet.enable` (*false*) When *true*, the program browser will organize the programs by (nested) facets. When *false*, programs are organized as per the folder structure on the file system
- `program_repo.facet.facets` (*""*) Comma-separated list of facets, in the order of nesting. Supported facets refer to the [program metadata](Program-metadata) and are "*author*", "*year*", "*tape*", "*blocks*" and "*color*" (type of monitor)



### Program browser

Settings related to the [program browser](Features#program-browser)

- `program_browser.style` (*classic*) The program browser style as either "*classic*" or "*modern*"
- `program_browser.style.<mode>` (*""*) Overrides the general setting `program_browser.style` for a specific [run mode](Run-modes) being either "*desktop*", "*entertainment*" or "*javacpc*"
- `program_browser.cover_images.folders` (*repository*) The cover image to show for folders in the program browser, as either "*repository*" (sourced from the [program repository](Program-repository)), "*featured*" (featured program inside the folder) or "*none*" (some browsers may autogenerate a placeholder image in this case)
- `program_browser.cover_images.folders.<style>` (*featured* for "*modern*" style) Overrides the general setting `program_browser.cover_images.folders` for a specific program browser style being either "*classic*" or "*modern*"
- `program_browser.cover_images.programs` (*repository*) The cover image to show for programs in the program browser, as either "*repository*" (sourced from the [program repository](Program-repository)) or "*none*" (some browsers may autogenerate a placeholder image in this case)
- `program_browser.cover_images.programs.<style>` (*""*) Overrides the general setting `program_browser.cover_images.programs` for a specific program browser style being either "*classic*" or "*modern*"
- `program_browser.startup_animation.trigger` (*DELAYED*) For program browsers that feature a startup animation, defines when the animation is triggered, as either "*ALWAYS*", "*NEVER*" or "*DELAYED*". The value may also be specified in lowercase

When the style is *classic*, the following settings apply
- `program_browser.classic.mini_info.show` (*true*) When *true*, some information about the currently selected program is shown while browsing
- `program_browser.classic.theme.*` A group of settings defining visual properties of the program browser including colors

When the style is *modern*, the following settings apply
- `program_browser.modern.outlines.border_clipping_fix` (*true*) When *true*, prevents the clipping of outline borders, a visual artefact observed on some displays



### Basic program staging

Settings related to the [staging](Basic-program-staging) of Basic source code programs

- `basic_staging.enable` (*true*) When *true*, enables the emulation of file IO instructions in Basic source code programs. This is a global setting that can be overridden by individual programs via their [program metadata](Program-metadata)
- `basic_staging.delay_file_operations` (*true*) When *true*, file IO instructions are artificially delayed for a more authentic reproduction (for example, binary loading a screen image block by block into the graphics memory)
- `basic_staging.minify.level` (*2*) The minification level used to reduce the Basic source code after staging expansion. Higher values change the original source code more substantially. The value range is from 0 (no minification) to 10 (maximum minification)
- `basic_staging.minify.print_stats` (*false*) When *true*, minification statistics (before vs after) are logged



### Power off

Settings related to powering off the *Amstrad PC*

- `poweroff.animate.message` (*"Goodbye"*) The message shown in animation when powering off. Alternative messages can be concatenated using the pipe character ('|') as the message separator. The animation also provides a delay allowing the configured *system command* (see next) to be cancelled by pressing `Shift-Esc`. The animation may be cancelled while still executing the *system command* by pressing just `Esc`
- `poweroff.command` (*""*) A host *system command* to be executed when powering off, for example a shell script or executable
- `poweroff.command.<mode>` (*""*) Overrides the general setting `poweroff.command` for a specific [run mode](Run-modes) being either "*desktop*", "*entertainment*" or "*javacpc*"
