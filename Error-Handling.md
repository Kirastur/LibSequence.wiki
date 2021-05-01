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
