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

### `public LibSequenceRunResult execute(String sequencerName)`
Executes the sequence with the given name. You can run a sequence more than once at the same time.
The returned object is a handle to the instance of the sequence you have just started.

### `public LibSequenceRunResult cancel(String sequenceName)`
Cancel all running sequences with the given name. If more than one instance is running at the same time, all of them are cancelled.

### `public Set<LibSequenceRunningSequence> queryRunningSequences()`
Get a list of all running sequences. For each running instance of a sequence the list contains the instance handle.

### `public LibSequenceConfigResult reload()`
Reload all sequences from the LibSequence's config.yml. Currently running sequences are not affeced, they are still continuing using the old definitions. The new definitions are only used in subsequent starts.

# Output and errors
All errors, debug messages etc. are printed in the context of the LibSequence plugin.
