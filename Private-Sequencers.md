# Out-of-the-Box Private Sequencer
You can simply instanciate the out-of-the-box _LibSequenceSequencer_ object if you don't want do add any additional functionality.
First you must define the start-options. The "startOptions"-object does currently contain two options:

### Include Commands
Enables the "command" action. Same as "orchestrator.enableCommandAction" in config.yml

### Enable Chain Events
Enables the _PlayerInteraction Listener_ for the ChainManager resolver. Same as "orchestrator.enableChainEvents" in config.yml

## Example
    LibSequenceStartOptions startOptions = new LibSequenceStartOptions(startupMaxCurrentSequences,
        orchestratorEnableCommandAction, orchestratorEnableChainEvents);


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
    protected LibSequenceReloadManage createReloadManager()

The "Plugin" in the constructor is only needed to register the EventListener, start Bukkit tasks, and to connect to other plugins (PlaceholderAPI).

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

* All sections are unregistered
* No directory is refering to this sequencer

