Before you can publish your own sequences in a directory, you must register yourself (which means your ownerToken) at the directory. During this registration you must define, which permission you will grant to the directory. For this you need the **LibSequenceDirectoryOptions**-object.

# Directory Permissions
### CanCancel
If you publish a sequence in a directory, you automatically grant all directory users the right to start your sequnces. But what about cancel sequences?
Of course the starter can cancel the sequence because he has the _LibSequenceRunningSequence_ object. Depending on the purpose of your sequences it can be suitable to cancel sequences exactly how to start sequences.

If you set the Flag cancCncel to true, the running instances of your sequences are listed also in the directroy and could be queried using the _findRunningSequences_-function. They also can be cancelled using the _cancel_-function.

If this Flag is set to false, the running instances of the sequences are not listed in _findRunningSequences_, and cannot be cancelled using the _cancel_-function (they can still cancelled with _LibSequenceRunningSequence_.cancel() if the caller has access to the _LibSequenceRunningSequence_-object itself).

### IncludeAll
If you publish your sequences to the directory, you can definie if you want to publish all of the sequences in your callback-section, or if your want to register only selected sequences indiviudually.

If this Flag is set to true, during registration and on every reload, a _syncAllMySequences_ is automatically called, so all sequences appearing new in the section are added to the directroy and gone sections are removed.

**Hint**: You must have a valid section before you can register your ownerToken. If you don't have one, the directoy will create a dummy section by calling  `preregisterSection`.

# Accessing the directroyOptions-object
    public boolean canCancel()
Query the current State of the CanCancel-Flag.

    public void setCanCancel(boolean canCancel)
Set the new state for the CanCancel-Flag.

    public boolean isIncludeAll()
Query the current State of the IncludeAll-Flag.

    public void setIncludeAll(boolean includeAll)
Set the new state for the CanReload-Flag.

