You can write your own objects inherited from the LibSequence objects.

To initialize a private sequencer, you can do the following:
In the _LibSequenceSequencer_ object overwrite the following procedures and create your own Managers:

    protected LibSequenceActionManager createActionManager();
    protected LibSequenceConfigManager createConfigManager();
    protected LibSequenceRunManager createRunManager();
    protected LibSequencePlaceholderManager createPlaceholderManager();
    protected LibSequenceChainManager createChainManager();

Or simply instanciate your own _LibSequenceSequencer_ object if you don't want do add any additional functionality.

The "Plugin" in the constructor is only needed to register the EventListener and to connect to other plugins (PlaceholderAPI).

Please see the source code for more information about the used objects.

