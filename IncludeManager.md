# Overview
The IncludeManager handles the different include-rules to buildup a player list an action can deal with. Plese see the chapter about [[Includes]] to get a list the out-of-the-box include-rules delivered together with the LibSequence.

# Using includes in custom actions
You need includes if you want to develop an action which deals with a list of players and not only with the sender/initiator. You can simply ask the _runningSequence_ to do it for you. This object handles all include-rules at once, so you do not need to care about which individual include-rules are defined in the current step. 

    public LibSequenceIncludeResult performIncludes(LibSequenceConfigStep configStep)

The default "notify" and "title" actions perform in exact this way.

# Developing your own include-rules
With the SequencerAPI you can register additional include-rules which can be used e.g. in the "notify"-action.

### registerInclude
    public LibSequenceIncludeResult registerInclude(String includeName, LibSequenceInclude include)
Register a new include

# LibSequenceInclude Object
The LibSequenceInclude is an abstract interface which defines an include-rule. You must implement the following functions:

### performInclude
    public LibSequenceIncludeResult performInclude(String includeName, String valueText, boolean inverseSearch, LibSequenceRunningSequence runningSequence)
Perfoms an include. The includeName is given because the object itself is not aware of the name he is registered with. The "valueText" is the string which shoud be used to determine the playerlist.
The inverseSearch is directly derived from the "!" Inverse-Operator in the attribute value, so you do not need to parese your valueText for it. Is is in the response of your object to build the correct inverse list if needed.

The exclude-operatror "-" is fully managed by the IncludeManager so your custom include-rule does not need to care about it.

