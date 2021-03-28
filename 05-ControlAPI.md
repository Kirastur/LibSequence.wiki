The ControlAPI is a another way to execute the sequences defined in the LibSequence's config.yml. It does much the same as the commands described in the chapter before.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    lsAPI=LibSequenceProvider.getAPI();
    ControlAPI=lsAPI.getController();

# Using the ControlAPI

### `public List<String> getNames()`
Gives you a list of all availaible sequences. Only sequences which have passed the syntax check are included.

### `public boolean hasSequence(String sequenceName)`
Check if a sequence with a given name is known and executable by the LibSequence.

### `public boolean hasPermission(Player player, String sequenceName)`
Check if the given player has the permission to execute the given sequence. The needed permission is "libsequence.sequence._sequencename_".

### `public LibSequenceRunResult execute(String sequenceName)`
Executes the sequence with the given name. You can run a sequence more than once at the same time.
The return is a status object containing a link to the instance of the sequence you have just started or the error information.

### `public LibSequenceRunResult cancel(String sequenceName)`
Cancel all running sequences with the given name. If more than one instance is running at the same time, all of them are cancelled.

### `public Set<LibSequenceRunningSequence> queryRunningSequences()`
Get a list of all running sequences. For each running instance of a sequence the list contains the instance handle.

### `public LibSequenceConfigResult reload()`
Reload all sequences from the LibSequence's config.yml. Currently running sequences are not affeced, they are still continuing using the old definitions. The new definitions are only used in subsequent starts.

# class LibSequenceRunResult
This object is the return if you try to start or cancel a sequence. It contains a link to the running sequence instance or the error information.

### `public final LibSequenceRunningSequence newSequence`
This is the link to running instance of a sequence. It is safe to discard the RunResult-object because the LibSequence maintainans an internal list of all running sequences.

### `public final String sequenceName`
This string contains the name of the sequence.

### `public final LibSequenceRunErrors errorCode`
This Enum contains the error or "LSRERR_OK" if all is OK. Please see LibSequenceRunErrors or the SequencerAPI for more information.

### `public final LibSequenceConfigResult configResult`
This object contains more infos about the syntax error if the start is rejected due to a configuration error. Please see the SequencerAPI for more information.

### `public Boolean hasError()`
True if the operation (start or cancel) as delivered an error. You can see quere the errorCode or toString() for more information.

### `public String toString()`
Deliveres a textual message of the current error.


This object is a handle to a running sequence instance. It contains also an error-code and error-string tf the sequence could not be started.
f

# Output and errors
All errors, debug messages etc. are printed in the context of the LibSequence plugin.
