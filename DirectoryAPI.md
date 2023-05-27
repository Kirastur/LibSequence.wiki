Directories are a simple way to share sequences between plugins. One plugin can publish its sequences in a directory and share this directory. Another application can select a sequence from the directory and start it.

There can exists more than one Directory on the Minecraft server, but one directory has a prominent position: the **Public Directory**. The Public Directory can accessed by the DirectoryAPI from any other plugin, so sequences published in the Public Directory can be used from all plugins. The other directories are private, which means it's the job of the sharing application to define a way how other plugins get their own directory.

# Prerequisits

### runnerToken
Befor you can start sequences from the Directoy you must create a runnerToken (see [[Tokens]]). This object identifies youself resp. your plugin as the owner of running instance of the sequence. You can use the same RunnerToken for all sequences you start.

    LibSequenceToken runnerToken = new LibSequenceToken();


### RunOptions
If you want to start a sequence, you need a [[RunOptions]] object. This object contains additional start-parameters e.g. the initiator or the logger. For example if the sequence start is triggered by a _PlayerInteractEvent_, you can create the runOption object as follows:

    LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
    runOptions.setInitiator = playerInteractEvent.getPlayer();

The runOptions is fully optional, so you can safely use _null_ on any LibSequence funtions requesting this object.

### DirectoryOptions
If you want to publish your own sequences in the directroy, you need a [[directoryOptions]] Objects which defines what permissions are delegated to the directory:

* **CanCancel**: Allow other plugins to cancel sequences you provide
* **IncludeAll**: All sequences in the section are automatically published, so there is no need for individual registering

# Getting the DirectoryAPI object
Before you can use the DirectoryAPI, you must fetch the DirectoryAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();

# Using the DirectoryAPI
There are several functions to query the public directroy and start sequences published in the public directory:

### getAllSequenceNames
    public Set<String> getAllSequenceNames()
Return a list of all sequence names published in the directory.

### getRunnableSequenceNames
    public Set<String> getRunnableSequenceNames()
Return a list with the name of all sequences which are published in the directory and are ready to start. Broken sequences (e.g. sequences with syntax error) are not included.

### hasRunnableSequence
    public boolean hasRunnableSequence(String sequenceName)
Check if a sequence with the given name does exist in the directory and is ready to be executed (which means the sequence has no syntax error).

### getSequenceOwnerName
    public String getSequenceOwnerName(String sequenceName) throws LibSequenceDirectoryException
Sequences are published in the directory by name. You only need to know the name of the sequence to start it. It dosn't matter which plugin has published the sequence. But in some circumstances you want to know witch pluging has contributed a specific sequence, so you can use this function to query this.

An exception is thrown if the given sequenceName is not found in the directory.

### execute
    public LibSequenceRunningSequence execute(LibSequenceToken runnerToken, String sequenceName,
        LibSequenceRunOptions runOptions) throws LibSequenceDirectoryException;

This starts a sequence listed in the directory. You must provide a runnerToken, to claim the ownership of the the new running instance of the sequence. You can specify additional information like the _initiator_ in the [[runOptions]]. You can specify additional information like the _initiator_ in the [[runOptions]]. Please see the example below. Also see [[Tokens]].

The result is a handle to the running sequence instance. If the sequence is not found or can not start, an exception is thrown.

# Manage running sequences
After you have started a sequence, you certainly want to manage the sequences currently running on the system.

### _LibSequenceRunningSequence_.cancel
    	public void cancel()
When you start a new sequence, you receive a _LibSequenceRunningSequence_-Object. This object is used to control this specific sequence. The most important command is "cancel" to cancel this sequence. If you do not have this handle, you need a _find_ before.

### findRunningSequences
    public List<LibSequenceRunningSequence> findRunningSequences(String sequenceName)
The owner can define if other plugins can cancel a sequence after the sequence was started (Remember: If the sequence was started by yourself, you already have the LibSequenceRunningSequence-object, so you can always cancel this sequence). But if you want to cancel sequences started by other plugins, you must first find this object. With findRunningSequences you get a list of LibSequenceRunningSequence objects with all the sequences which are currently running and where the owner has allowed others to cancel them.

### cancel
    public int cancel(String sequenceName) throws LibSequenceDirectoryException
Cancel all currently running sequences with the given name. The return value is the number of sequences that are cancelled by this action (and zero if no sequence with this name is running).

An exception is thrown if the given name is unknown or the owner has forbidden the cancellation.

# Publishing my own sequences in the directory
There are two options how you can contribute sequences to the directoy. You can use our all-in-one service function, or provide the sequences manually.

### addSequencesFromFile
    public void addSequencesFromFile(Plugin plugin, LibSequenceToken ownerToken,
        String fileName, String fileSection)
        throws LibSequenceConfigException, LibSequenceDirectoryException
Register the ownerToken as distributor, attach the given config-file and -section to the reloader, so that the file content is loaded as a section into LibSequence, and register the section with the directory option "includeAll" so all sequences in this section are published automatically.

* **plugin**: The plugin defines the data directory in the filesystem where the YAML file reside. The plugin name is also used as the section name.
* **ownerToken**: You must create an ownerToken first which will be used as an authentication handler to this section
* **fileName**: The file where the sequences should be read from. Can be NULL or "" if it's the default config.yml
* **fileSection**: Section inside the file where the sequences are stored. We suggest to use "sequences". If empty the root section is used.

### addSequencesFromFileLater
    public boolean addSequencesFromFileLater(Plugin plugin, LibSequenceToken ownerToken, String fileName,
        String fileSection)

The same, but loads the sequences one minecraft tick later. This is needed only for server start to take care that all custom actions are loaded before the sequences perform their syntax check.

### partialReloadFromConfigFile
    public int partialReloadFromConfigFile(LibSequenceToken ownerToken)
        throws LibSequenceException

Reload the sequences from a specific file.

### registerContributor
    public void registerContributor(LibSequenceToken ownerToken, String sectionName,
        LibSequenceDirectoryOptions directoryOptions) throws LibSequenceDirectoryException

Before you can publish your own sequences, you need to register yorself as a sequence provider. You identifiy yourself by your ownerToken..
Register a new Directory contributor. A contributor is a config section which wants to publish its sequences in this directory. If this is a registration for an existing ownerToken, the old registration gets deleted. If the ownerToken not already has a section, a dummy section is created (see [[ConfigManager]] for more details). The [[directoryOptions]]-object is described in a separate chapter.

### unregisterContributor
    public void unregisterContributor(LibSequenceToken ownerToken)
Remove all published sequences from the directory and unregister the section associated with the given ownerToken.

### hasDirectoryContributor
    public boolean hasDirectoryContributor(LibSequenceToken ownerToken)
Check if the given ownerToken is registered as a contributor for publishing sequences.

### addSequence
    public void addSequence(LibSequenceToken ownerToken, String sequenceName)
        throws LibSequenceDirectoryException
Publish a sequence with the given name in the directory. 

If the name does already exists, an exception is thrown. If the name exists, but the sequence behind is not valid, the name gets overwritten instead.

### removeSequence
    public void removeSequence(LibSequenceToken ownerToken, String sequenceName)
        throws LibSequenceDirectoryException
Remove the sequence with the given name from the directory. You can only remove your own sequences.

An exception is thrown if you try to remove a foreign sequence.

### isMySequence
    public final boolean isMySequence(LibSequenceToken ownerToken, String sequenceName)
Check if the sequence with the given name belongs to the given owner.

### clearAllMySequences
    public int clearAllMySequences(LibSequenceToken ownerToken)
Removes all sequences from the directory which are previously registered by the ownerToken.

### Reload
    public int reload() throws LibSequenceException
Reloads all sequences. Simply calls the sequeceAPI for this. So you don't need to leave the directoyAPI only for reloading sequences. The return-value is the number of sequences loaded.

An exception is thrown if any of the section-reloads detect a failure (e.g. a syntax error in sequence definition).

### refreshDirectory
    public void refreshDirectory() throws LibSequenceDirectoryException
Repopulate the directory with all sequences from contributrs which have the directotyOption Flag _includeAll_ set. Normally this is done automatically when you add/remove a contributor or perform a reload. So I hope you never need this.

### isDisabled
    public boolean isDisabled()
Returns TRUE if the directory has already shut down (e.g. because server is stopping). In this case you cannot start new sequences.

# Example
If you want to start the demo sequence using the DirectoryAPI, you can use the following code:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();
    
    LibSequenceToken runnerToken = new LibSequenceToken();

    LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
    runOptions.setInitiator(commandSender);
    
    try {
        execute(runnerToken, "demo", runOptions);
    } catch (LibSequenceDirectoyException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }

The _plugin_ is a minecraft Plugin-object. The [[runOptions]] is optional, also the _commandSender_, which  e.g. can be retrieved from a minecraft command _onExecure_ to an _onPlayerInteract_-Event.

Another example showing how to publish your own events is included in the [[directoryOptions]] documentation.