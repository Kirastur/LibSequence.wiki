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



