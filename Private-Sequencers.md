# Out-of-the-Box Private Sequencer
You can simply instanciate the out-of-the-box _LibSequenceSequencer_ object if you don't want do add any additional functionality.
First you must define the start-options. The "startOptions"-object does currently contain two options:

### OPTION_INCLUDE_COMMAND
Enables the "command" action. Same as "orchestrator.enableCommandAction" in config.yml

### OPTION_ENABLE_CHAIN_EVENTS
Enables the _PlayerInteraction Listener_ for the ChainManager resolver. Same as "orchestrator.enableChainEvents" in config.yml

## Example
    LibSequenceStartOptions startOptions = new LibSequenceStartOptions();
    startOptions.setOption(LibSequenceStartOptions.OPTION_INCLUDE_COMMAND, true);
    startOptions.setOption(LibSequenceStartOptions.OPTION_ENABLE_CHAIN_EVENTS, true);
    LibSequenceSequencer sequencer = new LibSequenceSequencer(plugin, startOptions);

# Extend the functionallity of the Sequencer


You can write your own Sequencer based on the existing LibSequenceSequencer object.

The LibSequenceSequencer is only a simply gateway to export selected function from the different Managers to the application. The Managers are arranged in the Orchestrator. To extend the functionallity of the Sequencer, you must first inherit the LibSequenceSequencer object and override the "createOrchestrator(plugin, startOptions)" function to create your own orchestrator.

Then you create your own orchestrator by inherit and overwrite the creators for the different managers.



    protected LibSequenceIntegrationManager createIntegrationManager(Plugin plugin)
    protected LibSequencePlaceholderManager createPlaceholderManager()
    protected LibSequenceConditionManager createConditionManager()
    protected LibSequenceCheckManager createCheckManager()
    protected LibSequenceIncludeManager createIncludeManager()
    protected LibSequenceSyntaxManager createSyntaxManager()
    protected LibSequenceActionManager createActionManager()
    protected LibSequenceConfigManager createConfigManager()
    protected LibSequenceChainManager createChainManager()
    protected LibSequenceRunManager createRunManager()

The "Plugin" in the constructor is only needed to register the EventListener and to connect to other plugins (PlaceholderAPI).

Another integration point is the registration of the predefined actions, placeholders, chainresolver etc.

    protected void registerPredefinedPlaceholders()
    protected void registerPredefinedConditions()
    protected void registerPredefinedChecks()
    protected void registerPredefinedIncludes()
    protected void registerPredefinedActions(Boolean includeCommand)
    protected void registerPredefinedChains(Plugin plugin, Boolean enableChainEvents)

Please see the source code for more information about the used objects.

# Disposing a private Sequencer
You can dispose a sequencer only if the following conditions are fullfilled:

* The OPTION_ENABLE_CHAIN_EVENTS was disabled during creation
* All sections are unregistered
* No directory is refering to this sequencer

