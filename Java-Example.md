## First example
For our first example we want to start the out-of-the-box sequence "demo" from the LibSequence config.yml. With the default configuration settings this sequence is automatically published in the public directory, so we can access it from there.

If you want to use the High-Level Control API, you can use the folling code:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceController controlAPI = lsAPI.getController();

    String resultString =  controllAPI.execute("demo", null);
    plugin.getLogger().info(resultString);

If you want to do the same thing with the DirectoryAPI, you can use:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();
    
    LibSequenceToken runnerToken = new LibSequenceToken();

    try {
        execute(runnerToken, "demo", null);
    } catch (LibSequenceDirectoyException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }

Now let's get a bit in deeper. Suppose you want to set an initiator (e.g. one step in the sequence will send a message only to him) and want the logger to print debug-messages in the context of your plugin, you could extend the exampe as follows:

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();
    LibSequenceDirectory DirectoryAPI = lsAPI.getDirectory();
    
    LibSequenceToken runnerToken = new LibSequenceToken();

    LibSequenceRunOptions runOptions = new LibSequenceRunOptions();
    runOptions.setInitiator(commandSender);
    
    LibSequenceLoggerDefault logger = new LibSequenceLoggerDefault(plugin);
    logger.setEnableConsoleNotifications(true);
    runOptions.setLogger(logger);

    try {
        execute(runnerToken, "demo", runOptions);
    } catch (LibSequenceDirectoyException e) {
        plugin.getLogger().warning(e.getMessageCascade());
    }


In the next example we want load a new sequence and start it, using the sequencerAPI.
Copy the complete "sequences" section fom LibSequence's config.yml to your plugin's config.yml and rename the sequence form "demo" to "test" the. Now we can use the follwing code:

    LibSequenceAPI lsAPI=LibSequenceProvider.getAPI();
    LibSequenceSequencer sequencerAPI=lsAPI.getSequencer();

    LibSequenceToken ownerToken = new LibSequenceToken();
    sequencerAPI.attachConfigFileToReloader(plugin, ownerToken, null, "sequences");

    sequencerAPI.executeOwnSequence(ownerToken, "test", null);


## Ragnarök
We have written an complete plugin using the LibSequence. Please see [https://github.com/Kirastur/Ragnarok-shutdown](https://github.com/Kirastur/Ragnarok-shutdown)