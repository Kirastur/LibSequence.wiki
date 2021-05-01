This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's RunManager

### executeForeignSequence
    public LibSequenceRunResult executeForeignSequence(LibSequenceCallback callback, String securityToken, LibSequenceRunOptions runOptions)
This starts a foreign sequence. The sequence is identified by its SecurityToken. The sequence is running in your plugin context (given by YOUR callback-object), not in the context of the plugin which owns the section resp. the sequence.

### executeOwnSequence
    public LibSequenceRunResult executeOwnSequence(LibSequenceCallback callback, String sequenceName, LibSequenceRunOptions runOptions)
This starts a sequence with the given name. For authorization you must provide your callback-object. Only sequences contined in the section associated with this callback-object can be started by this way. If you want to start other sequences, you need the securityToken from the owner. 

### cancelSequence
    public LibSequenceRunResult cancelSequence(LibSequenceRunningSequence runningSequence)
Cancel the given sequence. The runningSequence is part of the LibSequenceRunResult (please see the [[Error Handling]] chapter for more information).

### cancelSequenceByName
    public LibSequenceRunResult cancelSequenceByName(LibSequenceCallback callback, String sequenceName)
Cancel all sequences with a given name. For authorization you must provide your callback-object. 

### queryRunningSequences
    public Set<LibSequenceRunningSequence> queryRunningSequences(LibSequenceCallback callback)
List all currently running instances of sequences contained in the given section.
