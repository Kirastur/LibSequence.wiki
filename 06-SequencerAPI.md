The SequencerAPI gives you more control over the sequeces. You can use your own set of sequences and manage them isolated from other plugins. So this is the main way if you want to use sequences as it is desiged for - as a library for your plugin.

# Shared Sequencer
The shared sequencer is the core of the library. It is a central point for managing sequences of different plugins.
Normally only one instance of a sequencer is running - this is the so called shared sequencer. But you can instanciate you own sequencer if you need to extend the functionallity of the java objects. But this is not covered in this chaper. Please see the source code on Github for more information.

# Sections



another way to execute the sequences defined in the LibSequence's config.yml. It does much the same as the commands described in the chapter before.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    lsAPI=LibSequenceProvider.getAPI();
    ControlAPI=lsAPI.getController();

# Using the ControlAPI
