# Overview
The Callback-object is needed in circumstances where the LibSequences must request further information from the owner or caller of a sequence. It is also used for sending notifications from the LibSequence to the owner plugin.

# Abstract Callback Interface
The Callback is designed as an abstract interface. You need to implement the following procedures:

### createConfigSection
    public LibSequenceConfigSection createConfigSection (LibSequenceActionValidator actionValidator)
       throws LibSequenceConfigException
The LibSequence calls this function every time the sequence definition must be read from source. This happens the first time direct afterwards a 3rd-party-plugin creates a new section or commands the LibSequence to reload the sequence definition.

Normally, the load process is under complete control of the 3rd-party-plugin, but we have implemented some helper function e.g. for reading the definitions from a *.yml file or from a nested Java Map object (see below).

The **actionValidator** is needed during this build process, so the procedure must simply store it and hand it over to the ConfigManager.

### getOwnerName
    public String getOwnerName()
Normally this function should simply call `plugin.getName()` to get the name of the plugin. This is only needed for some error-messages.

### scheduleTask
    public BukkitTask scheduleTask (BukkitRunnable task, Integer wait)
Normally this function should simply call `task.runTaskLater(plugin, wait)`. This is needed because the LibSecquence is not aware of the _Plugin_ object.

### onExecutionError
    public void onExecutionError (LibSequenceRunningSequence secuence, LibSequenceRunException e)
The LibSequence Plugin does not write itself any warnings or errors to console output or other destinations. Instead the LibSequence calls this callback procedure. Then the 3rd-party-plugin is responsible for handling the error, e.g. printing a message to the console.

### onCheckFailed
    public void onCheckFailed(LibSequenceRunningSequence sequence, String checkName, String failMessage)
Every time an action performs a "check" which fails, this function is called. In a production environment you can discard the info, but for testing it is sometimes helpful to know why a check has failed. 

### onPlaceholderWarn
    public void onPlaceholderWarn(LibSequenceRunningSequence sequence, String attributeName, String valueText)
If the PlaceholderManager have the suspicion that not all placeholders are replaced (e.g. too many remaining "%"), it will call this function. In a production environment you can discard the info, but for testing it is sometimes helpful to know if a placeholder replacement may have failed.

### debugSequenceStarted
    public void debugSequenceStarted(LibSequenceRunningSequence sequence)
This is a notification message which is called every time a new sequence was started. The 3rd-party-plugin can e.g. write a debug message to the console.

### debugSequenceStepReached
    public void debugSequenceStepReached(LibSequenceRunningSequence sequence, LibSequenceConfigStep step)
This is a notification message which is called every time a new step in sequence execution was started.

### debugSequenceCancelled
    public void debugSequenceCancelled(LibSequenceRunningSequence sequence)
This is a notification message which is called every time a running sequence was interrupted.

### debugSequenceFinished
    public void debugSequenceFinished(LibSequenceRunningSequence sequence)
This is a notification message which is called every time a running sequence has finished normally.

_It is quaranteed that you receive either a Cancelled or Finished callback at the end of every sqeuence._

# CallbackExtended
The extended version of the callback interface is only needed if you want to implement a private Controller (see [[ControlAPI]]). 

### printException
    public void printException(LibSequenceException e);
Since it's a goal of the ControlAPI to be exception-free, all exceptions must be handled in the callback. So on every exception in your private controller this function is called. Normally you would print the cascaded error-message to the server console.

# Generic implementation
To help you with handling the callback, we have created a very generic implementation of the Callback interface. In most circumstances you can use it without any modifications. But you can inherited it and add your own business logic if you want.

### LibSequenceCallbackGeneric
    public LibSequenceCallbackGeneric(Plugin plugin)
This is the constructor for the callback-object. The _plugin_ is you minecraft plugin object.

### ConsoleNotifications
    public boolean isEnableConsoleNotifications()
    public void setEnableConsoleNotifications(boolean enableConsoleNotifications)
The Generic Callback has an integrated mechanism to printout all info-messages received through the debugSequence... fuctions to the server-console. With this function you can control this feature. It also effects Placeholder-warnings and check-fail reports. Default is false.

### InitiatorNotifications
    public boolean isEnableInitiatorNotifications()
    public void setEnableInitiatorNotifications(boolean enableInitiatorNotifications)
Normally a sequence is started by a chain or by another business logic. The logic starts the sequence and is done, the lateron errors and exceptions are reported to the server console. But for debugging it could be useful if the initiator (CommandSender) also gets a notification that something has failed on the sequence. So you can enable this feature here. Default is false.

### getOwnerName;
    public String getOwnerName() {
This simply calls `plugin.getName();`

### getSectionIdentifier
    protected String getSectionIdentifier()
Get the section name in the config-file where the sequences are defined in. Per default, this is "sequences".

### getConfigurationSection
    public ConfigurationSection getConfigurationSection ()
This defines the bukkit configuraton-file section where the sequences should be read from. If not overwritten it uses the 3rd-party-plugin's config.yml file and searches there for a section which name is taken from _getSectionIdentifier_.

### createConfigSection
    public LibSequenceConfigSection createConfigSection (LibSequenceActionValidator actionValidator)
       throws LibSequenceConfigException
This simply creates the ConfigSection by reading it from a *.yml configuration file. The file source is defined in _getConfigurationSection_.

You do not need to handle the exception, this is done by LibSequence itself.

### scheduleTask
    public BukkitTask scheduleTask (BukkitRunnable task, Integer wait)
As described above, this calls only `task.runTaskLater(plugin, wait)`.

### onCheckFailed
    public void onCheckFailed(LibSequenceRunningSequence sequence, String checkName, String failMessage)
Print a debug notification to console when a check fails (only if `enableConsoleNotifications` is set to true).

### onPlaceholderWarn
    public void onPlaceholderWarn(LibSequenceRunningSequence sequence, String attributeName, String valueText)
This is called as an informational notification only that it may has happend that a placeholder was not resolved during placeholder resolving. If  `enableConsoleNotifications` is set to true, an info-message is printed to the server-console.

### printException
    public void printException(LibSequenceException e)
Prints the given exception to the server console,

### onExecutionError
    public void onExecutionError(LibSequenceRunningSequence secuence, LibSequenceRunException e)
Print a warning to console when an error occurs during sequence execution. If _InitiatorNotifications_ are enabled, the initiator is also notified.

### printSequenceMessage
    public void printSequenceMessage(LibSequenceRunningSequence sequence, String message)
Print the given message as _Info_ to the console (only if `enableConsoleNotifications` is set to true).

### All of `debugSequence...`
A string containing a debug message is created and then _printSequenceMessage_ is called.
