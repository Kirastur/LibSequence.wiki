# Overview
The IncludeManager handles the different include-rules to buildup a player list an action can deal with. Plese see the chapter about [[Includes]] to get a list the out-of-the-box include-rules delivered together with the LibSequence.

# Using includes in custom actions
You need includes if you want to develop a plugin which deals with a list of players and not only with the sender/initiator. You can simply ask the _runningSequence_ to do it for you. This object handles all include-rules at once, so you do not need to care about which individual include-rules are defined in the current step. 

    public LibSequenceIncludeResult performIncludes(LibSequenceConfigStep configStep)

The default "notify" and "title" actions perform in exact this way.

# Developing your own include-rules
With the SequencerAPI you can register additional include-rules which can be used e.g. in the "notify"-action.

### registerInclude
    public LibSequenceIncludeResult registerInclude(String includeName, LibSequenceInclude include)
Register a new include
