The *Amstrad PC* application requires the `javacpc.ini` configuration file from *JavaCPC* although it can be extended

Documented here are the keys (settings) that were added to support the extra [features](Features) of *Amstrad PC* and/or some original keys of interest. To remain backwards compatible with older versions of `javacpc.ini`, for instance on [client distributions](Distribute-using-getdown), the application falls back on default values that are also documented here


## Syntax

The syntax of the `javacpc.ini` configuration file continues to follow the Java [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) `key = value` line format



## Specify the config file

By default, *Amstrad PC* will look for the file `javacpc.ini` in the current folder. This can be overridden at startup by the system property `javacpc-ini-read` as follows
```
java -Djavacpc-ini-read="javacpc.ini" ...
```

By default, any *modifications* during the application run are in-memory only and not persisted back to the file. This can be overridden by explicitely specifying an *output configuration file* via the system property `javacpc-ini-write`. Typically, this will point to the same file so that changes during one application run are persisted and carried over to the next application run

```
java -Djavacpc-ini-read="javacpc.ini" -Djavacpc-ini-write="javacpc.ini" ...
```

> Note: The [distribution launcher](Distribute-using-getdown#run-a-distribution) follows this paradigm



## Startup overrides

One can override a setting in the startup command by setting a system property `javacpc.<key>=<value>`. For example to start the *Amstrad PC* in [kiosk mode](Run-modes#kiosk-mode) with audio muted, one could use

```
java -Djavacpc-ini-read="javacpc.ini" -Djavacpc-ini-write="javacpc.ini" -Djavacpc.mode="KIOSK" -Djavacpc.audio="false" ...
```

> Note: Startup overrides also persist to the *output configuration file*, if any



- list custom properties with default values
