# API-Calls
With the SequencerAPI you can register additionls check-rules which can be used in the "check"-action.

### `public LibSequenceCheckResult registerCheck(String checkName, LibSequenceCheck check)`
Registers a new check.

# LibSequenceCheck Object
The LibSequenceCheck is an abstract interface which defines a check-rule. You must implement the following functions:

### `public LibSequenceCheckResult performCheck (String checkName, String valueText, Plugin plugin, LibSequenceRunOptions runOptions)`
Perfoms a check. The checkname is given because the object itself is not aware of the name he is regsiered with. The "valueText" is the string to test.

If the check fails, the function shoud use "LSCERR_FALSE" in the result-object to declare this is a regular check-fail and not an error.
