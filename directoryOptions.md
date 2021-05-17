Before you can publish your own sequences in a directory, you must register yourself (which means your callback-object) at the directory. During this registration you must define, which permission you will grant to the directory. For this you need the **LibSequenceDirectoryOptions**-object.

# Directory Permissions
### CanCancel
If you publish a sequence in a directory, you automatically grant all directory users the right to start your sequnces. But what about cancel sequences?
Of course the starter can cancel the sequence because he has the _LibSequenceRunningSequence_ object. Depending on the purpose of your sequences it can be suitable to cancel sequences exactly how to start sequences.

If you set the Flag cancCncel to true, the running instances of your sequences are listed also in the directroy and could be queried using the _findRunningSequences_-function. They also can be cancelled using the _cancel_-function.

If this Flag is set to false, the running instances of the sequences are not listed in _findRunningSequences_, and cannot be cancelled using the _cancel_-function (they can still cancelled with _LibSequenceRunningSequence_.cancel() if the caller has access to the _LibSequenceRunningSequence_-object itself).

### CanReload
With this flag you give the directory the right to force a reload of your sequences. It is allowed by design that sequences can change during server runtime. So during the design-phase of your sequence, you can modify your sequence, reload them and check if it now fits better to your need. If you anyway plans to publsh your sequences in a directory, you can use the directory to reload your sequences, so you do not need to implement your own reload trigger. Especially if you use the Public Directory, you can use the LibSequence's minecraft-command **/sequence reload** to trigger a reload of your sequences.

If this Flag set is set to false, a directory reload-call has no impact on the sequences in your callback-section.

### IncludeAll
If you publish your sequences to the directory, you can definie if you want to publish all of the sequences in your callback-section, or if your want to register only selected sequences indiviudually.

If this Flag is set to true, during registration and on every reload, a _syncAllMySequences_ is automatically called, so all sequences appearing new in the section are added to the directroy and gone sections are removed.

**Hint**: You must have a valid section before you can register your callback. Sine section creation can fail (e.g. because of a syntax error on one of the sequences), you should call `preregisterSection` first.

# Accessing the directroyOptions-object
    public boolean canCancel()
Query the current State of the CanCancel-Flag.

    public void setCanCancel(boolean canCancel)
Set the new state for the CanCancel-Flag.

    public boolean canReload()
Query the current State of the CanReload-Flag.

    public void setCanReload(boolean canReload)
Set the new state for the CanReload-Flag.

    public boolean isIncludeAll()
Query the current State of the IncludeAll-Flag.

    public void setIncludeAll(boolean includeAll)
Set the new state for the CanReload-Flag.

# Example
If you want all of your sequences are getting published in the Public Directory, you can use the following code:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();

    LibSequenceCallbackGeneric callback = new LibSequenceCallbackGeneric(plugin);

    LibSequenceDirectoryOptions directoryOptions = new LibSequenceDirectoryOptions();
    directoryOptions.setCanCancel(true);
    directoryOptions.setCanReload(true);
    directoryOptions.setIncludeAll(true);
    
    try {
        directory.registerProvider(callback, directoryOptions);
        directory.reload();
    } catch (LibSequenceException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }

This example presupposes that you have defined your sequendes in your plugin's config.yml in a section called "sequences". For a first step you can just copy this section including the demo-sequence from LibSequence's config.yml, and rename the sequences there.

Please remember: Sequences are accessed by name, so ony one sequence with a given name can exists.

To specify other locations, you must modify the [[Callback]].
