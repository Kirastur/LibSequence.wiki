The SequencerAPI gives you more control over the sequeces. You can use your own set of sequences and manage them isolated from other plugins. So this is the main way if you want to use sequences as it is desiged for - as a library for your plugin.

# Shared Sequencer
The shared sequencer is the core of the library. It is a central point for managing sequences of different plugins.
Normally only one instance of a sequencer is running - this is the so called shared sequencer. But you can instanciate you own sequencer if you need to extend the functionallity of the java objects. This is not covered in this chaper, please see the source code on Github for more information.

# Sections
A section is a set of sequences delivered by a single source. Normally every plugin which delivres a sequence is a "source". But you can split up your plugin to be seen as more than one source.
All sequences of a section has the same "owner". Only the owner can start, cancel or modify a sequence. The owner can create a "token" for the sequence and can give this token to other plugins, you they are able to start the sequence even if they are not the owner.

# 




another way to execute the sequences defined in the LibSequence's config.yml. It does much the same as the commands described in the chapter before.

# Getting the ControlAPI object
Before you can use the ControlAPI, you must fetch the ControlAPI-Object first.

    lsAPI=LibSequenceProvider.getAPI();
    ControlAPI=lsAPI.getController();

# Using the ControlAPI
