# Overview
The CheckManager handles the different check-rules you can use e.g. in the "check"-action. Plese see the chapter about [[Checks]] to get a list the out-of-the-box check-rules delivered together with the LibSequence.

# Using checks in custom actions
If you want to develope a custom action which uses checks, you can simply ask the _runningSequence_ to do the checks for you. This object handles all check-rules at once, so you do not need to care about which individual check-rules are defined in the current step. 

    public boolean performChecks(LibSequenceConfigStep configStep) throws LibSequenceCheckException

A return of TRUE means the check was successfull, a FALSE means a check fail. An exception is thrown if something unexpected happens during the check.

The default "check"-action performs its test in exact this way.

Don't forget to answer "hasCheck()" with TRUE in your action-object, so the Syntax Validator can respect this.

# Developing your own check-rules
With the SequencerAPI you can register additional check-rules which can be used e.g. in the "check"-action.

### registerCheck
    public void registerCheck(String checkName, LibSequenceCheck check) throws LibSequenceCheckException
Registers a new check.

Every _checkName_ must start with "check_". If this is not fulfilled, an Exception is thrown during registration.

# LibSequenceCheck Object
The LibSequenceCheck is an abstract interface which defines a check-rule. You must implement the following functions:

### performCheck
    public String performCheck(
                        String checkName,
                        String valueText,
                        Plugin plugin,
                        LibSequenceRunOptions runOptions)
                    throws LibSequenceException
Perfoms a check. The checkName is given because the object itself is not aware of the name he is registered with. The "valueText" is the string to test.

If the check fails, the function shoud return a String describing the fail. If the check is OK, a NULL or an empty string must returned.

The inverse operatror "!" is fully managed by the checkManager so your custom check-rule does not need to care about it.

# Exception
If something unexpected happens during a check, a **LibSequenceCheckException** is thrown. You can throw an exception in one of the following ways:

    public LibSequenceCheckException(String contextName, LibSequenceCheckErrors errorCode, String errorDetailText)
    public LibSequenceCheckException(String contextName, LibSequenceException cause)
    public LibSequenceCheckException(String contextName, LibSequenceCheckErrors errorCode, String errorDetailText, Throwable cause)

The _contextName_ is the Name of the check (checkName), the errorCode is one of the enum below.

# Error Codes
The following errorCodes are defined:

* LSKERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSKERR_USER_DEFINED_ERROR ("User defined error")
* LSKERR_CHECK_NOT_FOUND ("Check not found")
* LSKERR_CHECK_ALREADY_EXISTS ("Check already exists")
* LSKERR_SYNTAX_ERROR ("Syntax error")
* LSKERR_NO_INITIATOR ("No initiator given")
* LSKERR_NOT_A_PLAYER ("Initiator must be a player")
* LSKERR_VALUE_MISSING ("Value is missing")
* LSKERR_NOT_NUMERIC ("Value is not numeric")




