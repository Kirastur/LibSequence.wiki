## Introduction
LibSequence is designed to run a sequence of actions with predefined waits between each step.

Each Step contains:
* An Action which shoud be performed
* Optional data needed by the action
* An optional wait before jumpover to the next step

An Action can be
* A predefined action delivered together with LibSequence
* A Mincecraft command
* A custom action provied by 3rd party plugins using the LibSequence API

A Sequence is an ordered list of steps. The steps are executed straight forward one by one in the defined order. Branches, loops, jumps etc. are not implemented. The sequence stops after the last step is executed or a dedicated "check" fails.

## Features
* Support placeholders (local placeholders and PlaceholderAPI)
* Can resolve chains (Player => Button => CommandBlock => Sequene) to detect the correct initiator
* Support multiple languages to print messages to each player in his own language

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
You upload your own sequences into the scheduler using the _SequencerAPI_. These schedules can be read from your own *.yml files delivered with your plugin, or you build the sequence on-the-fly inside you plugin using java MAP objects.
Then you can use the SequencerAPI to start your sequences or handover a security token to other plugins so they can start your sequences.
This is the most common way the LibSequence is designed to use for.

### 4.  Use private sequencers (no API needed)
You can build you own Java objects which inherits the LibSequence objects to extend the LibSequence functionallity. You use the methods defined in the objects to load and execute sequences.

## Enhancing functionality
Furthermore there are many places in the LibSequence where you can hook in and register your own handlers to extend different part of the LibSequence.

### Custom Actions
You can define you own actions and provide them for use by other plugins. Actions can be public (thay can be used in any sequence) or using an access control (to make them private).

### Custom Cheks
Checks are performed by the out-of-the-box "check" action. You can add additional checks the "check"-action can test for.

### Custom Placeholder Resolver
You can implement you own method to resolve placeholders, e.g. for calculating specific check conditions or message customization.

### Custom Chain Resolver
If you have a specific need to detect the real initiator (player) of an interaction, you can add your own chain resolver, e.g. if you have a complicated redstone logic.

## Your first step
Together with the plugin default config you receive an example sequence called "demo". Simple run "/libsequence start demo" from the console. If this command should be executed by a player, you must give him the permissions "libsequence.command.start" and "libsequence.sequence.demo" first.

