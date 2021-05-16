Directories are a simple way to share sequences between plugins. One plugin can publish its sequences in a directroy and share the directory, and another application an select a sequence from the directroy and start it.

There can exists more than one Directroy on the Minecraft server, but one directory has a prominent position: the **Public Directory**. The Public Directory can accessed by the DirectoryAPI from any other plugin, so sequences published in the Public Directory can be used from all plugings. The other directories are private, which means it's the job of the sharing application do define a way how other plugins get their own directory.

# Getting the DirectoryAPI object
Before you can use the DirectoryAPI, you must fetch the DirectoryAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();

# Using the DirectoryAPI
There are several functions to query the directroy and start sequences published in the directory:

### getAllSequenceNames
    public Set<String> getAllSequenceNames()
Return a list of all sequence names pubished in the directory.

### getRunnableSequenceNames
    public Set<String> getRunnableSequenceNames()
Return a list with the name of all sequences which are published in the directory and are ready to start. Broken sequences (e.g. sequences with syntax error) are not included.

### hasRunnableSequence
    public boolean hasRunnableSequence(String sequenceName)
Check if a sequence with the given name does exist in the directory and is ready to be executed (which means the sequence has no syntax error).

### getSequenceOwnerName
    public String getSequenceOwnerName(String sequenceName) throws LibSequenceDirectoryException
Sequences are published in the directory by name. You only need to know the name of the sequence to start it. It dosn't matter which plugin has published the sequence. But in some circumstances you want to know witch pluging has contributed a specific sequence, so you can use this function to query this.

An exception is thown if the given sequenceName is not found in the directroy.

### execute
    public LibSequenceRunningSequence execute(
                                          String sequenceName,
                                          LibSequenceRunOptions runOptions,
                                          LibSequenceCallback callback) 
                                      throws LibSequenceDirectoryException;

This starts a sequence listed in the directory. You must provide YOUR [[callback]]-object so the sequence can run in YOUR plugin-context, not in the context of the sequence owner. You can specify additional information like the _initiator_ in the [[runOptions]]. Please see the example below.

The result is a handle to the running sequence instance. If the sequence is not found or can not start, an exception is thrown.

# Running Sequences
After you have started a sequence, you certainly want to manage the sequences currently running on the system.

### _LibSequenceRunningSequence_.cancel
    	public void cancel()
When you start a new sequence, you receive a _LibSequenceRunningSequence_-Object. This object is used to control this specific sequence. The most important command is "cancel" to cancel this sequence. If you do not have this handle, you need a _find_ before.


### findRunningSequences
    public Set<LibSequenceRunningSequence> findRunningSequences(String sequenceName)
The owner can define if other plugins can cancel a sequence after the sequence was started (Remember: If the sequence was started by you, you have the LibSequenceRunningSequence-object, so you can alway cancel this sequence). But if you want to cancel sequences started by other plugins, you first must find this object. With findRunningSequences you get a set of LibSequenceRunningSequence objects with all sequences which are currently running and where the owner has allowed others to cancel them.

### cancel
    public int cancel(String sequenceName) throws LibSequenceDirectoryException
Cancel all currently running sequences with the given name. The return walue is the number of sequences that are canceled by this acion (and zero if no sequence with this name is running).

An exception is thrown if the given name is unknown or the owner has forbidden the cancellation.

# Publishing my own sequences in the directory



### isMySequence
public final boolean isMySequence(String sequenceName, LibSequenceCallback callback) {

