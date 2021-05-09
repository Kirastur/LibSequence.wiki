## First example

Copy the complete "sequences" section fom LibSequence's config.yml to your plugin's config.yml (so you can use the "demo" sequence inside of your own plugin). Then include the following code in your plugin:

    // Get the LibSequence Sequencer API     
    LibSequenceSequencer sqSequencer = LibSequenceProvider.getAPI().getSequencer();
	
    // Generate the callback object with all defaults
    // Replace "plugin" with your plugin object
    LibSequenceCallback sqCallback = new LibSequenceCallbackGeneric(plugin);

    try {
        // Load the sequence definition
        sqSequencer.loadSection(sqCallback);

        // Set the Options
        LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
        // Add needed options here (or leave it blank)
 
        // Start the sequence
        LibSequenceRunningSequence runningSequence = sqSequencer.executeOwnSequence(sqCallback, "demo", runOptions);

        // Unload the sequence definition
        // It is safe to unload while the sequence is still running
        sqSequencer.removeSection(sqCallback);

    } catch (LibSequenceException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }


## Ragnarök
We have written an complete plugin using the LibSequence. Please see [https://github.com/Kirastur/Ragnarok-shutdown](https://github.com/Kirastur/Ragnarok-shutdown)