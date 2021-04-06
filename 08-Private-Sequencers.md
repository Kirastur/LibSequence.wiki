You can write your own objects inherited from the LibSequence objects. Please be aware that you cannot use the predefined actions in private sequencers.

To initialize a private sequencer, you can do the following:
In the _LibSequenceSequencer_ object overwrite the following procedures and create your own Managers:

    protected LibSequenceActionManager createActionManager();
    protected LibSequenceConfigManager createConfigManager();
    protected LibSequenceRunManager createRunManager();

Or simply instanciate your own _LibSequenceSequencer_ object if you don't want do add any additional functionality.

Please see the source code for more information about the used objects.

