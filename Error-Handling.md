API function calls often returns a "Result"-Object. Every Manager has defined it's own Result-Object, but all are build on top of the same mechanism.

# Result-Object
### `public boolean hasError()`
True if the Result represents an ERROR, False if OK (success).

### `public final _xxx_ errorCode`
ENUM representation of the error. Please see the list below.

### `public final String errorSubText`
Additional info to the error (e.g. a filename if this is a File-Not-Found error).

### `public String toString()`
Generate a textual representation of the error.

### `public final String sequenceName`
Name of the sequence the Result belogs to.

### `public final integer stepNr`
Number of the step (if applicable) the Result belongs to.

### `public final LibSequenceRunningSequence newSequence` (only Run)
If a new sequence instance was started, this object contains the handler object of the new running instance.

### `public final LibSequenceActionResult actionResult` (only Config)
If the sequence validate check generates a syntax error, this contains the action error with more specific info.

### `public final LibSequenceConfigResult configResult` (only Run)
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

