This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's RunManager.

# SequencerAPI

### executeForeignSequence
    public LibSequenceRunningSequence executeForeignSequence(ibSequenceToken runnerToken,
        LibSequenceToken securityToken, LibSequenceRunOptions runOptions)
        throws LibSequenceRunException 
This starts a foreign sequence. The sequence is identified by its SecurityToken. The sequence is running in LibSequence plugin context.

An exception is thrown if the security token does not match to any sequence or the sequence could not be started.

### executeOwnSequence
    public LibSequenceRunningSequence executeOwnSequence(LibSequenceToken ownerToken,
        String sequenceName, LibSequenceRunOptions runOptions) 
        throws LibSequenceRunException 
This starts a sequence with the given name. For authorization you must provide your ownerToken. Only sequences contained in the section associated with this ownerToken can be started by this way. If you want to start other sequences, you need the securityToken from the owner. 

An exception is thrown if for some circumstances the sequence could not be started, e.g. if there is no sequence with the given name or the sequence has not passed the syntax valdation.

### executeSequence
    public LibSequenceRunningSequence executeSequence(LibSequenceToken runnerToken,
        LibSequenceConfigSequence configSequence, LibSequenceToken securityToken, LibSequenceRunOptions runOptions)
        throws LibSequenceRunException 

This starts the explicit given sequence. There is no need that the sequence is placed in a ConfigSecion or Directory. You can even build the sequence on the fly just before, by creating a new ConfigSequence object.

### cancelSequence
    public void cancelSequence(LibSequenceRunningSequence runningSequence)
       throws LibSequenceRunException
Cancel the given sequence.

An exception is thrown if the sequence is not running, e.g. if it is already finished. if you want an exceptionless way to cancel the sequence, just call _LibSequenceRunningSequence_.cancel()

### cancelSequenceByName
    public int cancelSequenceByName(LibSequenceToken runnerToken, String sequenceName)
Cancel all sequences with a given name. For authorization you must provide your runnerToken-object. The return value is the number of sequences cancelled.

### findRunningSequences
    public List<LibSequenceRunningSequence> findRunningSequences(LibSequenceToken runnerToken)
List all currently running sequences which where started by the given runnerToken, regardless of the sequence-owner.

### sneakRunningSequencesOwnedByMe
    public List<LibSequenceRunningSequence> sneakRunningSequencesOwnedByMe(LibSequenceToken ownerToken)
List all currently running sequneces which are owned by you, regardless who has stared them.

# Exception
A _LibSequenceRunException_ contails the following information:

* String sequenceName
* int stepNr
* LibSequenceRunErrors errorCode

and also the properites inherited from LibSequenceException (errorDetailText, cause). The LibSequenceException "contextName" is automatically build from sequenceName and stepNr.

# Error Codes
The following errorCodes are defined:
* LSRERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSRERR_USER_DEFINED_ERROR ("User defined error")
* LSRERR_NOT_FOUND ("Sequence not found")
* LSRERR_NOT_AUTHORIZED ("Not authorized to run sequence")
* LSRERR_TOO_MANY ("There are too many sequences running at the same time")
* LSRERR_CONFIG ("There are errors in the sequence config")
* LSRERR_NOT_RUNNING ("The requested sequence is not running")
* LSRERR_SINGLETON_RUNNING ("The singeton sequence is already running")
* LSRERR_ACTION_AUTH_FAILED ("At least one action is not authorizing us")
* LSRERR_CHAIN_RESOLVE_FAILED ("Failed resolving chains")

# Examples
See [[Logger]] and [[ReloadManager]].
