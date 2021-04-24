# Overview
The Callback-object is needed in circumstances where the LibSequences must request further information from the owner of a sequence. It also used for sending notifications from the LibSequence to the owner plugin.

# Abstract Callback Interface
The Callback is disigned as an abstract interface. You need to implement the following procedures:

### `public LibSequenceConfigSection createConfigSection (LibSequenceActionValidator actionValidator)`
The LibSequence calls this fuction every time the sequence definition must be read from source. This happens the first time direct afterwards a 3rd-party-plugin creates a new section or commands the LibSequence to reload the sequence definition.

Normally, the load process is under complete control of the 3rd-party-plugin, but we have implemented some helper function e.g. for reading the definitions from a *.yml file or from a nested Java Map object (see below).

The actionValidator is needed during this build process, so the procedure must simply store it and hand it over to the ConfigManager.

### `public BukkitTask scheduleTask (BukkitRunnable task, Integer wait)`
Normally this function should simply call `task.runTaskLater(plugin, wait)`. This is needed because the LibSecquence is not aware of the _Plugin_ object.

### `public void onExecutionError (LibSequenceRunningSequence secuence, LibSequenceActionResult actionError)`
The LibSequence Plugin does not write itself any warnings or errors to console output or other destonations. Instead the LibSequence calls this callback procedure. Then the 3rd-party-plugin is responsible for handling the error, e.g. pringing a message to the console.

### `public void debugSequenceStarted(LibSequenceRunningSequence sequence)`
This is a notification message which is called every time a new sequence was started. The 3rd-party-plugin can e.g. write a debug message to the console.

### `public void debugSequenceStepReached(LibSequenceRunningSequence sequence, LibSequenceConfigStep step)`
This is a notification message which is called every time a new step in sequence execution was started.

### `public void debugSequenceCancelled(LibSequenceRunningSequence sequence)`
This is a notification message which called every time a running sequence was interrupted.

### `public void debugSequenceFinished(LibSequenceRunningSequence sequence)`
This is a notification message which called every time a running sequence has finished normally.

_It is quaranteed that you receive either a Cancelled or Finished callback at the end of every sqeuence._

# Generic implementation
To help you with handling the callback, we have created a very generic implementation of the Callback interface. In most circumstances you can use it without any modifications. But you can inherited it any add your own business logic if you want.

### `public LibSequenceCallbackGeneric(Plugin plugin, boolean enableConsoleNotifications)`
This is the constructor for the callback-object. The Generic callback has an integrated mechanism to printout all messages received through the debugSequence... Fuctions to the server-console. During creation you can enable or disable this feature.

### `protected String getSectionIdentifier()`
Get the name in the config-file where the sequences are defined in. Per default, this is "sequences".

### `public ConfigurationSection getConfigurationSection ()`
This defines the bukkit configuraton-file section where the sequences should be read from. If not overwritten it uses the 3rd-party-plugin's config.yml file and searches there for a section named "sequences:"

### `public LibSequenceConfigSection createConfigSection (LibSequenceActionValidator actionValidator)`
This simply creates the ConfigSection by reading it from a *.yml configuration file. The file source is defined in _getConfigurationSection_.

### `public void printCheckFailed(String messageText)`
Print a notification if a check-step returns a FALSE.

### `public void printError(String errorText)`
Print a warning if an error occurs during sequence execution

### `public void onExecutionError (LibSequenceRunningSequence secuence, LibSequenceActionResult actionError)`
Detects if the error is a check-fail and call "printCheckFailed" or "printError" if not.

### `public BukkitTask scheduleTask (BukkitRunnable task, Integer wait)`
As described above, this calls only `task.runTaskLater(plugin, wait)`.

### All of `debugSequence...`
A string containing a debug message is created and then _printSequenceMessage_ is called.

### `public void printSequenceMessage(LibSequenceRunningSequence sequence, String message)`
Prints the given message as _Info_ to the console (only if `enableConsoleNotifications` is set to true).
