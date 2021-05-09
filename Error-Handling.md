# Exception
Every time an error occured, a **LibSequenceException** is thrown. Most Managers define their own child-object from this (e.g. LibSequenceConfigException, LibSequenceRunException etc.). The derivations are described in the chapter of each Manager. Here we will discuss the general functionallity of the LibSequenceException.

# Elements
Each LibSequenceExceptions carries the following information:

### contextName
    public String getContextName()
The contextName is used in different ways for the different managers. The ActionManager stores here the name of the action, while on the other hand the RunManager stores the sequence name and the step number the running sequence is currently in.

### errorName
    public String getErrorName()
This contains a textual representation of the error, mostly the text defined together with the errorCode of each Manager.

### errorDetailText
    public String getErrorDetailText()
This contains additional information about the error, e.g. the original string which fails to be parsed as an integer.

# Cascaded Exceptions
It is normal that Exceptions are cascaded. Let's have an example. You define a "check_region", but the region does not exists in WorldGuard. The cascade is now:

RunManager => ActionManager => CheckManager => IntegrationManager

Every manager enrich the exception with his own information about the error, e.g. sequence name and step from the runmanager.

If for example in out demo Ragnarök plugin the region is missing, the complete exception text would be:

    shutdown Step 1: Action error >>> check: Check error >>> check_region: Integration call error >>> WorldGuard: region not found: ragnarok1

# Functions
You can query every LibSequenceExeptions with the following functions:

### getTitle
    public String getTitle()
Gets a generic title for the exception, e.g. "Config error" or "Syntax error".

### getContextName
    public String getContextName()
Gets information about the current _context_, e.g. sequence name and step, or action name.

### getErrorName
    public String getErrorName()
Gets the text of the error, mostly taken from an errorcode, e.g. "Required attribute is missing".

### getErrorDetailText
    public String getErrorDetailText()
Gets the additional information about the error.

### getMessageCascade
    public String getMessageCascade()
This function returns a string containing all information from the exception and the child exception (cause), like the example above.

### hasJavaException
    public boolean hasJavaException()
This is true, if the root cause oh the exeption is a Java-Exception. It is false if the complete cascade only contains other LibSequenceException elements.



## 




# API
API function calls often returns a "Result"-Object. This is an implementation of the result-interface. Results can be cascaded, which means, every result-object can include another result-object as "subResult", e.g.

* The RunManager detects a Syntax-Error during sequence preparation
* The action failes because of a check-failure

There can be theoretically more then 2 levels of cascading, but in the current implementation max. 2 (master => sub) are used.

# LibSequenceResult Interface

### hasError
    public abstract boolean hasError()
Returns TRUE if the Return-Object indicates an error. Returns false if the ErrorCode is one of the LSxERR_OK enums.

### getLabel
    public abstract String getLabel()
Get a String with a short name of the error.

### getSubResult
    public LibSequenceResult getSubResult()
Gets the sub-result.

### toString
    public String toString()
Gets a detailed error message, also containing the message text of the sub-error.

# Implementations
Every Manager has defined its own Result-Object, but all are build on top of the interface mentioned above.

### _xxx_ errorCode`
    public final _xxx_ errorCode
ENUM representation of the error. Please see the list below.

### sequenceName`
    public final String sequenceName
Name of the sequence the Result belogs to.

### stepNr`
    public final integer stepNr
Number of the step (if applicable) the Result belongs to.

### newSequence (only Run)
    public final LibSequenceRunningSequence newSequence
If a new sequence instance was started, this object contains the handler object of the new running instance.

### actionResult (only Config)
    public final LibSequenceActionResult actionResult
If the sequence validate check generates a syntax error, this contains the action error with more specific info.

### configResult` (only Run)
    public final LibSequenceConfigResult configResult
Normally a sequence is checked on load. But the check is done also just before execution. If this 2nd syntax checked fails, this Result-Object contains the error (it is the same as if the sequence was checked on load, so we don't expect syntax errors on runtime, but we always want to be sure...)

# Config-Errors
* LSCERR_OK ("OK")
* LSCERR_USER_DEFINED_ERROR ("User defined error")
* LSCERR_ACTION ("Unspecified error within action")
* LSCERR_KEY_SYNTAX_ERROR ("Syntax error in key")
* LSCERR_MISSING_ACTION ("Action is missing or empty")
* LSCERR_WAIT_NOT_NUMERIC ("Wait is not numeric or not in range")
* LSCERR_STEP_ENUM ("Error in step enumeration")
* LSCERR_SEQUENCE ("Cannot identify sequence")
* LSCERR_SECTION_NOT_FOUND ("Section not found")
* LSCERR_SECTION_ALREADY_EXISTS ("Section already exists")
* LSCERR_SECTION_GENERATION_ERROR ("Cannot get section generation data")

# Run-Errors
* LSRERR_OK ("OK")
* LSRERR_USER_DEFINED_ERROR ("User defined error")
* LSRERR_NOT_FOUND ("Sequence not found")
* LSRERR_NOT_AUTHORIZED ("Not authorized to run sequence")
* LSRERR_TOO_MANY ("There are too many sequences running at the same time")
* LSRERR_CONFIG ("There are errors in the sequence config")
* LSRERR_NOT_RUNNING ("The requested sequence is not running")
* LSRERR_SINGLETON_RUNNING ("The singeton sequence is already running")
* LSRERR_ACTION_AUTH_FAILED ("At least one action is not authorizing us")

# Action-Errors
* LSAERR_OK ("OK")
* LSAERR_USER_DEFINED_ERROR ("User defined error")
* LSAERR_ACTION_NOT_FOUND ("Action not found")
* LSAERR_ACTION_ALREADY_EXISTS ("Action already exists")
* LSAERR_MISSING_ATTRIBUTE ("Required attribute is mssing")
* LSAERR_WRONG_INSTANCE ("Step belongs to another instance")
* LSAERR_NOT_AUTHORIZED ("Action is not authorizied")
* LSAERR_EXCEPTION ("Exception caught")
* LSAERR_UNKNOWN_VALUE ("Unknown attribute value")
* LSAERR_CHECK_FAILED ("Check failed")

# Check-Errors
* LSCERR_OK ("OK")
* LSCERR_FALSE ("check returns FALSE")
* LSCERR_CHECK_NOT_FOUND ("Check not found")
* LSCERR_CHECK_ALREADY_EXISTS ("Check already exists")
* LSCERR_USER_DEFINED_ERROR ("User defined error")
* LSCERR_SYNTAX_ERROR ("Syntax error")
* LSCERR_NOT_NUMERIC ("Value is not numeric")
* LSCERR_VALUE_MISSING ("Value is missing")
* LSCERR_NOT_A_PLAYER ("Initiator must be a player")
