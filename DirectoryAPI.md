Directories are a simple way to share sequences between plugins. One plugin can publish its sequences in a directroy and share the directory, and another application an select a sequence from the directroy and start it.

There can exists more than one Directroy on the Minecraft server, but one directory has a prominent position: the **Public Directory**. The Public Directory can accessed by the DirectoryAPI from any other plugin, so sequences published in the Public Directory can be used from all plugings. The other directories are private, which means it's the job of the sharing application do define a way how other plugins get their own directory.

# Getting the DirectoryAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();

# Using the DirectoryAPI
There are several functions to query the directroy and start sequences published in the directory

### getAllSequenceNames
    public Set<String> getAllSequenceNames()
Return a list of all sequence names pubished in the directory.

### getRunnableSequenceNames
    public Set<String> getRunnableSequenceNames()
Return a list with the name of all sequences which are published in the directory and are ready to start. Broken sequences (e.g. sequences with syntax error) are not included.

### hasRunnableSequence
    public boolean hasRunnableSequence(String sequenceName)
Check if a sequence with the given name does exisis in the directory and is ready to be executed (which means the sequence has no syntax error).

### getSequenceOwnerName
    public String getSequenceOwnerName(String sequenceName) throws LibSequenceDirectoryException
Sequences are published in the directory by name. You only need to know the name of the sequence to start it. It dosn't matter which plugin has published the sequence. But in some circumstances you want to know wich pluging has contributed a specific sequence, so you can use this function to query this.

An exception is thown if the given sequenceName is not found in the directroy.


public final boolean isMySequence(String sequenceName, LibSequenceCallback callback) {
public final boolean isMySequence(String sequenceName, LibSequenceCallback callback) {
public final boolean isMySequence(String sequenceName, LibSequenceCallback callback) {
public LibSequenceRunningSequence execute(String sequenceName, LibSequenceRunOptions runOptions, LibSequenceCallback callback) throws LibSequenceDirectoryException {
public Set<LibSequenceRunningSequence> findRunningSequences(String sequenceName) {
public int cancel(String sequenceName) throws LibSequenceDirectoryException {
