# Overview
The SequencerAPI gives you more control over the sequeces. You can use your own set of sequences and manage them isolated from other plugins. So this is the main way if you want to use sequences as it is desiged for - as a library for your plugin. Please see [[Java Example]] for some example implementations.

# Shared Sequencer
The shared sequencer is the core of the library. It's the central point for managing sequences of different plugins.
Normally only one instance of the sequencer is running - this is the so called _shared sequencer_. But you can instanciate you own sequencer if you need to extend the functionallity of the java objects. There is an extra Chapter [[Private Sequencers]] for this in the documentation.

# Sections
A section is a set of sequences delivered by a single source. Normally every plugin which delivers sequences is a "source". But you can split up your plugin to be seen as more than one source.
All sequences of a section have the same "owner". Only the owner can start, cancel or modify a sequence. The owner can create a "securityToken" for the sequence and give this token to other plugins, so they are able to start the sequence even if they are not the owner.

# Token
Each section is identified by its ownerToken. The [[Token]] is needed to perform administrative operation on the section.

# Actions
Custom actions are also added using the the SequencerAPI. But this is covered is a separate chapter [[Custom Actions]].

# Getting the SequencerAPI object
Before you can use the SequencerAPI, you must fetch the SequencerAPI-Object first.

    LibSequenceAPI lsAPI=LibSequenceProvider.getAPI();
    LibSequenceSequencer SequencerAPI=lsAPI.getSequencer();

# Managers
The sequencer is build on top of subsystems, called "managers"
* The [[ConfigManager]] is responsible for parsing the sequence definitions and loading them into memory
* The [[RunManager]] manages a list of currently running sequence instances, and for starting and stopping them
* The [[ActionManager]] handles the registration ad execution of actions (which are part of a sequence step)
* The [[PlaceholderManager]] handles the replacement of placeholders in attributes.
* The [[ChainManager]] traces interactions to resolve chained interactions (e.g. Player => Button = > CommandBlock => Sequence)
* The [[CheckManager]] aggregates all kind of checks (region, permission, etc.)
* The [[IncludeManager]] creates a playerlist for actions which affects more than one player
* The [[ConditionManager]] is a simple way to make a boolean decision based on a string input
* The [[SyntaxManager]] performs the standard syntax validation of newly loaded sequences
* The [[IntegrationManager]] handles the link to other plugins (Worldguard, PlaceholerAPI)
* The [[ReloadManager]] handles the loading and reloading of sequences

# Exceptions
All errors are throws as Exceptions. Please see [[Error Handling]] for more information.


