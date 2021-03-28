The ControlAPI is a another way to execute the sequences defined in the LibSequence's config.yml. It does much the same as the commands described in the chapter before.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    lsAPI=LibSequenceProvider.getAPI();
    ControlAPI = lsAPI.getController();

# Using the ControlAPI

### public List<String> getNames()
Gives you a list of all availaible sequences.  Only sequences which have passed the syntax check are included.

### public boolean hasSequence(String sequenceName)
Check if a sequence with a given name is known by the LibSequence.

### public boolean hasPermission(Player player, String sequenceName)

### public LibSequenceRunResult execute(String sequencerName)

### public LibSequenceRunResult cancel(String sequenceName)

### public Set<LibSequenceRunningSequence> queryRunningSequences()

### public LibSequenceConfigResult reload()

# Output and errors
All errors, debug messages etc. are printed in the context of the LibSequence plugin.
