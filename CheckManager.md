# Overview
The CheckManager handles the different check-rules you can use e.g. in the "check"-action. Plese see the chapter about [[Checks]] to get a list the out-of-the-box check-rules delivered together with the LibSequence.

# Using checks in custom actions
If you want to develope a custom action which uses checks, you can simply ask the _runningSequence_ to do it for you. This object handles all check-rules at once, so you do not need to care about which individual check-rules are defined in the current step. 

    public LibSequenceCheckResult performChecks(LibSequenceConfigStep configStep)

The default "check"-action performs its test in exact this way.

# Developing your own check-rules
With the SequencerAPI you can register additional check-rules which can be used e.g. in the "check"-action.

### registerCheck
    public LibSequenceCheckResult registerCheck(String checkName, LibSequenceCheck check)
Registers a new check.

# LibSequenceCheck Object
The LibSequenceCheck is an abstract interface which defines a check-rule. You must implement the following functions:

### performCheck
    public LibSequenceCheckResult performCheck (String checkName, String valueText, Plugin plugin, LibSequenceRunOptions runOptions)
Perfoms a check. The checkName is given because the object itself is not aware of the name he is registered with. The "valueText" is the string to test.

If the check fails, the function shoud use "LSCERR_FALSE" in the result-object to declare this is a regular check-fail and not an error.

The inverse operatror "!" is fully managed by the checkManager so your custom check-rule does not need to care about it.
