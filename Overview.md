## Introduction
LibSequence is designed to run a sequence of actions with predefined waits between each step.

## Features
* Support placeholders (local placeholders and PlaceholderAPI)
* Can resolve chains (Player => Button => CommandBlock => Sequence) to detect the correct initiator
* Actions can be applied to a set of players (e.g. sending a message)
* Support multiple languages to print messages to each player in his own language
* Custom checks to abort a sequence if a predefined condition is not fulfilled (e.g. the player is outside a WorldGuard region)
* A lot of integration hooks, e.g. for custom actions, custom checks, custom chain resolver, custom player sets ...
* Permission System and Security Token to control sequence execution
* Integrated Directory to share sequences between plugins
* Detailed documentations as Github Wiki

## Example
    demo:
        1:
            action: broadcast
            message: Sequence is started by %PLAYER%
            wait-after-action: 10

        2:
            action: broadcast
            message: Second notification 10 Seconds later

        3:
            action: command
            command: time set noon

## Definitions
A **Sequence** is an ordered list of _steps_. The steps are executed straight forward one by one in the defined order. Branches, loops, jumps etc. are not implemented. The sequence stops after the last step is executed or a dedicated "check" fails.

Each **Step** contains:
* An _Action_ which shoud be performed
* Optional data needed by the action
* An optional wait before jumpover to the next step

An **Action** can be
* A predefined action delivered together with LibSequence
* A Mincecraft command
* A custom action provied by 3rd party plugins using the LibSequence API




## How to use
There are four ways you can use the LibSequence:

### 1. Use minecraft commands with local sequences
You define your sequence in the LibSequence config.yml.
The config file can contains more then one sequence, each sequence is identified by its unique name.
You can use the _command_ „/libsequence“ to start a sequence. The command can be executed by a player, a command block or from console. You can control which player is allowed to execute which sequences by using the normal minecraft permission system.

### 2. Use API with local sequences
You define your sequence in the LibSequence config.yml.
Then you use the LibSequence _ControlAPI_ to start a sequence. The ControlAPI is a simple high-level interface to start and stop predefined sequences.

### 3. Use API with the shared sequencer
You upload your own sequences into the scheduler using the _SequencerAPI_. These sequences can be read from your own *.yml files delivered with your plugin, or you build the sequence on-the-fly inside you plugin using java _map_ objects.
Then you can use the SequencerAPI to start your sequences or handover a security token to other plugins so they can start your sequences.
This is the most common way the LibSequence is designed to use for.

### 4.  Use private sequencers (no API needed)
You can build you own Java objects which inherits the LibSequence objects to extend the LibSequence functionallity. You use the methods defined in the objects to load and execute sequences.

## Extending functionality
Furthermore there are many places in the LibSequence where you can hook in and register your own handlers to extend different part of the LibSequence.

### Custom Actions
You can define you own actions and provide them for use by other plugins. Actions can be public (they can be used in any sequence) or using an access control (to make them private).

### Custom Includes
Some actions act on more than one player (e.g. sending a message). With includes you can build the set of players the action should applied to.

### Custom Checks
Checks are performed by the out-of-the-box "check" action. You can add additional checks the "check"-action can test for.

### Custom Placeholder Resolver
You can implement you own method to resolve placeholders, e.g. for calculating specific check conditions or message customization.

### Custom Chain Resolver
If you have a specific need to detect the real initiator (player) of an interaction, you can add your own chain resolver, e.g. if you have a complicated redstone logic.

## Your first step
Together with the plugin default config you receive an example sequence called "demo". Simple run "/libsequence start demo" from the console. If this command should be executed by a player, you must give him the permissions "libsequence.command.start" and "libsequence.sequence.demo" first.

