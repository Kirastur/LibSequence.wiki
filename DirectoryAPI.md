Directories are a simple way to share sequences between plugins. One plugin can publish its sequences in a directroy and share this directory. Another application can select a sequence from the directroy and start it.

There can exists more than one Directroy on the Minecraft server, but one directory has a prominent position: the **Public Directory**. The Public Directory can accessed by the DirectoryAPI from any other plugin, so sequences published in the Public Directory can be used from all plugings. The other directories are private, which means it's the job of the sharing application to define a way how other plugins get their own directory.

# Prerequisits

### Callback

Befor you can use the DirectoryAPI, you must create a [[Callback]] object. This object identifies youself resp. your plugin, so the LibSequence knows where it should send error messages to. In most circumstances you can use our generic callback object:

    LibSequenceCallback callback = new LibSequenceCallbackGeneric(plugin);


### RunOptions

If you want to start a sequence, you need a [[RunOptions]] object. This object contains additional start-parameters e.g. the initiator. For example if the sequence start is triggered by a _PlayerInteractEvent_, you can create the runOption object as follows:

    LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
    runOptions.setInitiator = playerInteractEvent.getPlayer();

The runOptions is fully optional, so you can safely use _null_ on any LibSequence funtions requesting this object.


### DirectoryOptions
If you want to publish your own sequences in the directroy, you need a [[directoryOptions]] Objects which defines what permissions are delegated to the directory:

* **CanCancel**: Allow other plugins to cancel sequences you provide
* **CanReload**: Allow other plugins to trigger a reload your sequences (e.g. from config.file)
* **IncludeAll**: All sequences in the callback section are automatically published, so there is no need for individual registering


# Getting the DirectoryAPI object
Before you can use the DirectoryAPI, you must fetch the DirectoryAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();

# Using the DirectoryAPI
There are several functions to query the public directroy and start sequences published in the public directory:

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

# Manage running sequences
After you have started a sequence, you certainly want to manage the sequences currently running on the system.

### _LibSequenceRunningSequence_.cancel
    	public void cancel()
When you start a new sequence, you receive a _LibSequenceRunningSequence_-Object. This object is used to control this specific sequence. The most important command is "cancel" to cancel this sequence. If you do not have this handle, you need a _find_ before.


### findRunningSequences
    public Set<LibSequenceRunningSequence> findRunningSequences(String sequenceName)
The owner can define if other plugins can cancel a sequence after the sequence was started (Remember: If the sequence was started by yourself, you already have the LibSequenceRunningSequence-object, so you can always cancel this sequence). But if you want to cancel sequences started by other plugins, you must first find this object. With findRunningSequences you get a set of LibSequenceRunningSequence objects with all the sequences which are currently running and where the owner has allowed others to cancel them.

### cancel
    public int cancel(String sequenceName) throws LibSequenceDirectoryException
Cancel all currently running sequences with the given name. The return value is the number of sequences that are cancelled by this action (and zero if no sequence with this name is running).

An exception is thrown if the given name is unknown or the owner has forbidden the cancellation.

# Publishing my own sequences in the directory
Before you can publish your own sequences, you need to register yorself as a sequence provider. You identifiy yourself by your callback-object:

### registerProvider
    public void registerProvider(
                      LibSequenceCallback callback,
                      LibSequenceDirectoryOptions directoryOptions)
                   throws LibSequenceDirectoryException

If the callback not already has a section, a dummy section is created (see [[ConfigManager]] for more details). The [[directoryOptions]]-object is described in a separate chapter.

### unregisterProvider
    public void unregisterProvider(LibSequenceCallback callback)
Remove all published sequences from the directory and unregister the callback. This is needed if you safely want to dispose the callback.

### hasDirectoryProvider
    public boolean hasDirectoryProvider(LibSequenceCallback callback)
Check if a callback is registered for publishing sequences.

### addSequence
    public void addSequence(String sequenceName, LibSequenceCallback callback)
        throws LibSequenceDirectoryException
Publish a sequence with the given name in the directory. 

If the name does already exists, an exception is thrown. If the name exists, but the sequence behind is not valid, the name gets overwritten instead.

### removeSequence
    public void removeSequence(String sequenceName, LibSequenceCallback callback)
        throws LibSequenceDirectoryException
Remove the sequence with the given name from the directory. You can only remove your own sequences.

An exception is thrown if you try to remove a foreign sequence.

### isMySequence
    public final boolean isMySequence(String sequenceName, LibSequenceCallback callback)
Check if the sequence with the given name belogs to the given callback.

### syncAllMySequences
    public int syncAllMySequences(LibSequenceCallback callback)
        throws LibSequenceDirectoryException
Instead of calling _addSequence_ for every sequence in your section, you can simply call this function. It removes all sequences from the directory which you do no longer have loaded in your section, and then adds all sequences from your section to the directory.

### clearAllMySequences
    public int clearAllMySequences(LibSequenceCallback callback)
Removes all sequences from the directory which are previously registered using the given callback-object.

# Reload
    public void reload() throws LibSequenceDirectoryException
Loads or Reloads the section from all callbacks (providers) where the [[directoryOptions]] allows a _reload_. Afterwards a _syncAllMySequences_ is called for all sections where the [[directoryOptions]] allows an _IncludeAll_.

An exception is thrown if any of the section-reloads detect a failure (e.g. a syntax error in sequence definition).

# Example
If you want to start the demo sequence using the DirectoryAPI, you can use the following code:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();
    
    LibSequenceCallbackGeneric callback = new LibSequenceCallbackGeneric(plugin);

    LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
    runOptions.setInitiator(commandSender);
    
    try {
        execute("demo", runOptions, callback);
    } catch (LibSequenceException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }

The _plugin_ is a minecraft Plugin-object. The [[runOptions]] is optional, also the _commandSender_, which  e.g. can be retrieved from a minecraft command _onExecure_ to an _onPlayerInteract_-Event.

Another example showing how to publish your own events is included in the [[directoryOptions]] documentation.