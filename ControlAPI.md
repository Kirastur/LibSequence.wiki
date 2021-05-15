The ControlAPI is a simple way to execute the sequences defined in the LibSequence's config.yml or which are published in the Public Directory by other plugings. It does the same as the commands described in the [[Commands and Permissions]] section.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceController controlAPI = lsAPI.getController();

# Using the ControlAPI

### getNames
    public List<String> getNames()

Give you a list of all availaible sequences. Only sequences which have passed the syntax check are included. If there are no sequences avail, the list is empty.

### hasSequence
    public boolean hasSequence(String sequenceName)
Check if a sequence with a given name is known and executable by the LibSequence.

### hasPermission
    public boolean hasPermission(CommandSender initiator, String sequenceName)
Check if the given CommandSender (player) has the permission to execute the given sequence. The needed permission is "libsequence.sequence._sequencename_".

### execute
    public String execute(String sequenceName, CommandSender initiator)
Execute the sequence with the given name. You can run a sequence more than once at the same time. The CommandSender can be a Player, the Console or simply NULL. The return value is "OK" if the sequence has started successfully, otherwise it contains the error text, ready for printout. The permissions are not checked here, so you should call _hasPermission_ before.

All errors are returned as string, so we don't expect a java exception here. If you want to use Placeholders, you should use DirectoryAPI or SequencerAPI instead.

### cancel
    public int cancel(String sequenceName)
Cancel all running sequences with the given name. If more than one instance is running at the same time, all of them are cancelled. The return value is the number of sequences cancelled.

### getRunningSequenceNames
    public List<String> getRunningSequenceNames()
Get a list of all running sequences which are cancelable. If more than one sequence with the same name is running, the sequence name is returned only once.

### reload
    public void reload()
Force the Public Directory to reload all sequences which are reloadble. This normally contains the sequences defined in the LibSequence's config.yml. Currently running sequences are not affeced, they are still continuing using the old definitions. The new definitions are only used in subsequent starts.

The return value is "OK" if the reload performed successfully for all sections, otherwiese it contains the error text, ready for printout.

# Example
To o start the demo-sequence, just call:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceController controlAPI = lsAPI.getController();
    String resultString =  controllAPI.execute("demo", null);
    plugin.getLogger().info(resultString);




    
