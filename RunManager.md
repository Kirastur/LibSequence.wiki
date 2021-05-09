This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's RunManager

### executeForeignSequence
    public LibSequenceRunningSequence executeForeignSequence(
                                              LibSequenceCallback callback,
                                              String securityToken,
                                              LibSequenceRunOptions runOptions
                                        ) throws LibSequenceRunException 
This starts a foreign sequence. The sequence is identified by its SecurityToken. The sequence is running in your plugin context (given by YOUR callback-object), not in the context of the plugin which owns the section resp. the sequence.

An exception is thrown if the security token does not match to any sequence or the sequence could not be started.

### executeOwnSequence
    public LibSequenceRunningSequence executeOwnSequence(
                                              LibSequenceCallback callback,
                                              String sequenceName,
                                              LibSequenceRunOptions runOptions
                                        ) throws LibSequenceRunException 
This starts a sequence with the given name. For authorization you must provide your callback-object. Only sequences contined in the section associated with this callback-object can be started by this way. If you want to start other sequences, you need the securityToken from the owner. 

An exception is thrown if for some circumstances the sequence could not be started, e.g. if there is no sequence with the given name or the sequence has not passed the syntax valdation.

### cancelSequence
    public void cancelSequence(LibSequenceRunningSequence runningSequence)
       throws LibSequenceRunException
Cancel the given sequence.

An exception is thrown if the sequence is not running, e.g. if it is already finished. if you want an exceptionless way to cancel the sequence, just call _LibSequenceRunningSequence_.cancel()

### cancelSequenceByName
    public int cancelSequenceByName(LibSequenceCallback callback, String sequenceName)
Cancel all sequences with a given name. For authorization you must provide your callback-object. The return value is the number of sequences cancelled.

### findRunningSequences
    public Set<LibSequenceRunningSequence> findRunningSequences(LibSequenceCallback callback)
List all currently running instances of sequences contained in the given section.
