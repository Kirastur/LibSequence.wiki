All config is done by the config.yml. 
The plugin does not write data to the config.yml itself, so any changes must be made offline. They take effect only after a restart of the minecraft server.
Only parameters defined in the „sequences“ section can be reloaded during runtime using the „/libsequence reload“ command.


# startup

### enableCommands: true
Enables the /libsequence command.
If the command is disabled, sequences can only be started by the API.

### enableControlAPI: true
Enables the ControlAPI.
The ControlAPI is only needed to start local sequences defined in the LibSequence's config.yml.
Sequences loaded in the Shared Sequencer are managed by the SequencerAPI, not by the ControlAPI.

### enableSequencerAPI: true
Enables the SequencerAPI.
The Sequencer API ist used if you are a plugin developer and are using LibSequence to run your own sequences. You don't need the SequencerAPI if you are instanciating the LibSequencer objects on your own (so called „private sequencers“).

The complete LibSequencer Framework is not startet up if all three options here are disabled. In this case, you can use only private sequencers.

# Orchestrator
### enableCommandAction: true
Using commands as part of a sequence is a security risk because they are executed in the console context. So we give you the option to disable them.

### enableChainEvents: true
Enables the event listener to resove chained interactions.

# Controller
### enableDebugOutput: true
The LibSequence Sequencer does not have any debug output. All Messages are sent to the callback-interface.

The Controller receives this messages through the _callbackGeneric_, so he has to deal with it.

If enabled, these messages are printout to the server console. If disabled, these messages are thrown away.

This has only effect on commands and ControllerAPI, not on SequencerAPI.

# sequences
Here you can define your sequences. You can delete the out-of-the-box „demo“ sequence.

# messages
If  you want to translate the player-messages to other languages, here you can adjust them. You can use a two-letter-code („de“) or a five-letter-code („de_de“) to identify the language. They are only used for the commands, not for the ControllerAPI or SequencerAPI.
