# Overview
The IncludeManager handles the different include-rules to buildup a player list an action can deal with. Plese see the chapter about [[Includes]] to get a list the out-of-the-box include-rules delivered together with the LibSequence.

# Using includes in custom actions
You need includes if you want to develop an action which deals with a list of players and not only with the sender/initiator. You can simply ask the _runningSequence_ to do it for you. This object handles all include-rules at once, so you do not need to care about which individual include-rules are defined in the current step. 

    public Set<CommandSender> performIncludes(LibSequenceConfigStep configStep)
       throws LibSequenceIncludeException

The default "notify" and "title" actions perform in exact this way.

Don't forget to answer "hasInclude()" with TRUE in your action-object, so the Syntax Validator can respect this.

# Developing your own include-rules
With the SequencerAPI you can register additional include-rules which can be used e.g. in the "notify"-action.

### registerInclude
    public void registerInclude(String includeName, LibSequenceInclude include) throws LibSequenceIncludeException {
Register a new include.

Every includeName must start with "include_". If this is not fulfilled, an Exception is thrown during registration.

# LibSequenceInclude Object
The LibSequenceInclude is an abstract interface which defines an include-rule. You must implement the following functions:

### performInclude
    public Set<CommandSender> performInclude(
                                      String includeName,
                                      String valueText,
                                      boolean inverseSearch,
                                      LibSequenceRunningSequence runningSequence)
                                  throws LibSequenceException
Perfoms an include. The includeName is given because the object itself is not aware of the name he is registered with. The "valueText" is the string which shoud be used to determine the playerlist.
The inverseSearch is directly derived from the "!" Inverse-Operator in the attribute value, so you do not need to parese your valueText for it. Is is in the response of your object to build the correct inverse list if needed.

The exclude-operatror "-" is fully managed by the IncludeManager so your custom include-rule does not need to care about it.

# Exception
If something unexpected happens during an include, a LibSequenceIncludeException is thrown. You can throw an exception in one of the following ways:

    public LibSequenceIncludeException(String contextName, LibSequenceIncludeErrors errorCode, String errorDetailText)
    public LibSequenceIncludeException(String contextName, LibSequenceException cause)
    public LibSequenceIncludeException(String contextName, LibSequenceIncludeErrors errorCode, String errorDetailText, Throwable cause)

The contextName is the Name of the include (includeName), the errorCode is one of the enum below.

# Error Codes
The following errorCodes are defined:

* LSIERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSIERR_USER_DEFINED_ERROR ("User defined error")
* LSIERR_INCLUDE_NOT_FOUND ("Include not found")
* LSIERR_INCLUDE_ALREADY_EXISTS ("Include already exists")
* LSIERR_SYNTAX_ERROR ("Syntax error")
* LSIERR_NO_INITIATOR ("No initiator given")
* LSIERR_VALUE_MISSING ("Value is missing")
