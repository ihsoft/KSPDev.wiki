# Background

Standard in-game debugging console (`Alt+F12`) is not very convenient when many third-party mods are installed in the game. There is a lot of flood, and it's hard to understand what mode produced which records. It becomes even harder to work with the console when records are being added at a high rate. This mod presens logs in a better organized form:

* Full screen window improves visibility.
* Advanced system of logs filtering. You can blacklist logs you don't want to see.
* Stack trace for any log record allows you figuring out the source.
* Each log record has a "source", a short version of full stack trace that says where this record came
  from.
* Log records has timestamps which help in retrospective analysis of the events.
* Ability to save the logs into files for even better retrospective analysis.
* A quick filter can be applied to see logs of the specific types only: INFO, WARNING, ERROR or
  EXCEPTION.
* Pause mode to freeze the view when logs records are added to fast.
* Two special modes for handling high frequency logs (e.g. when logging from `Update()` method). In
  _Condensed_ and _Smart_ modes multiple repeated records are collapsed into just one line!
* Console settings can be adjusted via `settings.cfg` file.

Read discussions, ask questions and suggest features on
[forum](http://forum.kerbalspaceprogram.com/index.php?/topic/150786-12-kspdev-logconsole-utils).

# Settings file values

## UI

Customizes UI representation and user interaction.

```
UI
{
	consoleToggleKey = BackQuote
	ColorSchema
	{
		errorLog = 1,0,0,1
		exceptionLog = 1,0,1,1
		infoLog = 1,1,1,1
		warningLog = 1,1,0,1
	}
}
```

* `consoleToggleKey`. Specifies a key that toggles console on/off. Any
  [KeyCode](https://docs.unity3d.com/ScriptReference/KeyCode.html) value can be used.
* `ColorSchema`. Holds color definition for each log level. Color value is a `RGBA` components
  separated by comma.

## LogInterceptor

Configures main module that accepts and sorts all incoming log records. This module is responsible
for detecting log record stack trace and _source_ name.

Source name is a full name of the method from which the log was written. Though, in many cases log
records are written via wrapper methods or via standard libraries, so picking up the first entry
from the calling stack is not a good idea. Interceptor uses override rules to skip meaningless names
in favor of the next value(s) deeper in the stack.

E.g. standard Unity way to emit a debug log is calling `Debug.Log()` method, and this method name
will always be the top entry on the stack. That's why interceptor by default is configured to skip
all sources started from `UnityEngine.Debug.`: the next entry in the stack is likely the real place
that requested log write.

```
LogInterceptor
{
	enableInterception = True
	maxLogLines = 1000
	ExactMatchOverride
	{
		source = <some string>
	}
	PrefixMatchOverride
	{
		sourcePrefix = <some string>
	}
}
```

* `enableInterception`. Turns on/off the whole intercepting logic. It's a quick way to rollback to the
  natural log handling without removing mod from the game.
* `ExactMatchOverride`. Specifies list of source names to ignore. The full case-sensitive match is expected.
* `PrefixMatchOverride`. Specifies list of source name prefixes to ignore. The full case-sensitive match is
  expected. Prefix doesn't need to end with `.` (period) but it's good idea to have it since this will help
  denoting namespace.

## LogFilter

This filter only affects what console presents in UI. It does _not_ affect log aggregators if any. Filter
values can be added via console UI but in order to remove added filter settings file needs to be edited
directly (see issue [#7](https://github.com/ihsoft/KSPDev/issues/7)).

```
LogFilter
{
	ExactMatchFilter
	{
		source = <some string>
	}
	PrefixMatchFilter
	{
		sourcePrefix = <some string>
	}
}
```

* `ExactMatchFilter`. Specifies list of source names to ignore. The full case-sensitive match is expected.
* `PrefixMatchFilter`. Specifies list of source name prefixes to ignore. The full case-sensitive match is
  expected.

_Note_ that when silencing sources thru the UI values in the lists may have non-ASCII symbols. That's okay
since many internally generated classes and methods in C# have non-ASCII format. Be careful when editing
settings file with these values since many editors just ignore such symbols.
