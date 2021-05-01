The ControlAPI is a another way to execute the sequences defined in the LibSequence's config.yml. It does much the same as the commands described in the [[Commands and Permissions]] section.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    LibSequenceAPI lsAPI=LibSequenceProvider.getAPI();
    LibSequenceController ControlAPI=lsAPI.getController();

# Using the ControlAPI

### getNames
    public List<String> getNames()

Gives you a list of all availaible sequences. Only sequences which have passed the syntax check are included.

### hasSequence
    public boolean hasSequence(String sequenceName)
Check if a sequence with a given name is known and executable by the LibSequence.

### hasPermission
    public boolean hasPermission(Player player, String sequenceName)
Check if the given player has the permission to execute the given sequence. The needed permission is "libsequence.sequence._sequencename_".

### execute
    public LibSequenceRunResult execute(String sequenceName, LibSequenceRunOptions runOptions)
Executes the sequence with the given name. You can run a sequence more than once at the same time.
The return is a status object containing a link to the instance of the sequence you have just started, or the error information.

The optional _runOptions_ can contain:
* Initiator (CommandSender)
* Placeholders
* Singleton Flag
* Action authorization keys

For more information about the runOption, please see the SequencerAPI [[runOptions]].

### cancel
    public LibSequenceRunResult cancel(String sequenceName)
Cancel all running sequences with the given name. If more than one instance is running at the same time, all of them are cancelled.

### queryRunningSequences
    public Set<LibSequenceRunningSequence> queryRunningSequences()
Get a list of all running sequences. For each running instance of a sequence the list contains the instance handle.

### reload
    public LibSequenceConfigResult reload()
Reload all sequences from the LibSequence's config.yml. Currently running sequences are not affeced, they are still continuing using the old definitions. The new definitions are only used in subsequent starts.

# class LibSequenceRunResult
This object is the return if you try to start or cancel a sequence. It contains a link to the running sequence instance, or an error-code and error-string if the sequence could not be started.

### newSequence
    public final LibSequenceRunningSequence newSequence
This is the link to running instance of a sequence. It is safe to discard the RunResult-object because the LibSequence maintains an internal list of all running sequences.

### sequenceName
    public final String sequenceName
This string contains the name of the sequence.

### errorCode
    public final LibSequenceRunErrors errorCode
This Enum contains the error or "LSRERR_OK" if all is OK. Please see [[Error Handling]] for more information.

### getSubResult
    public LibSequenceResult getSubResult()
This object contains more infos about the syntax error if the start is rejected due to a configuration error. Please see the _SequencerAPI_ for more information.

### hasError
    public boolean hasError()
True if the operation (start or cancel) has delivered an error. You can see query the _errorCode_ or _toString()_ for more information.

### getLabel
    public String getLabel()
Gives a short name of the error.

### toString
    public String toString()
Delivers a long textual message of the current error. This string also includes the error-text of the sub-error if avail.

# LibSequenceRunningSequence
This object is a handle to a running sequence instance. Please see the _SequencerAPI_ for more information. The documentation here is only an excerpt.

### cancel()
    public void cancel()
Cancels the current sequence instance. Other running sequences with the same name are not affected.

# Output and errors
All errors, debug messages etc. are printed in the context of the LibSequence plugin.
