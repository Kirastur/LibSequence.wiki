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
    public LibSequenceRunningSequence execute(String sequenceName, LibSequenceRunOptions runOptions)
       throws LibSequenceRunException
Executes the sequence with the given name. You can run a sequence more than once at the same time.
The return is the instance of the sequence you have just started.

The optional _runOptions_ can contain:
* Initiator (CommandSender)
* Placeholders
* Singleton Flag
* Action authorization keys

For more information about the runOption, please see the SequencerAPI [[runOptions]].

An exception is thrown if for some circumstances the sequence could not be started, e.g. if there is no sequence with the given name.

### cancel
    public int cancel(String sequenceName)
Cancel all running sequences with the given name. If more than one instance is running at the same time, all of them are cancelled. The return value is the number of sequences cancelled.

### findRunningSequences
    public Set<LibSequenceRunningSequence> findRunningSequences()
Get a list of all running sequences. For each running instance of a sequence the list contains the instance handle.

### reload
    public void reload() throws LibSequenceConfigException
Reload all sequences from the LibSequence's config.yml. Currently running sequences are not affeced, they are still continuing using the old definitions. The new definitions are only used in subsequent starts.

An exception is thrown if the new sequence definitions could not be loaded, e.g. if they contain a syntax error.

# LibSequenceRunningSequence
This object is a handle to a running sequence instance. Please see the [[Custom Actions]] for more information. The documentation here is only an excerpt.

### cancel()
    public void cancel()
Cancels the current sequence instance. Other running sequences with the same name are not affected.

# Output and errors
All errors, debug messages etc. are printed in the context of the LibSequence plugin. Please see [[Error Handling]] for more information about the exceptions.

Pest practice is to printout the exception-message using _LibSequenceException_.getMessageCascade()
