Even if you can load sequences manually by creating the section-object and register it at the [[ConfigManager]], it's best to automate this using ths ReloadManager. You implement the LibSequenceReloader interface, place your code for reloading there, and register this Reloader to the ReloadManager. 

To make things simpler, we have implemented a _ConfigFile_ Reloader which loads sequences from a YAML file in the plugin's config directory, e.g. the _config.yml_

### attachConfigFileToReloader
    public int attachConfigFileToReloader(Plugin plugin,
        LibSequenceToken ownerToken, String fileName,
        String fileSection) throws LibSequenceConfigException

Add a section to the reloader. The section gets automatically loaded.
* **plugin**: The plugin defines the data directory in the filesystem where the YAML file reside. The plugin name is also used as the section name.
* **ownerToken**: You must create an ownerToken first which will be used as an authentication handler to this section
* **fileName**: The file where the sequences should be read from. Can be NULL or "" if it's the default config.yml
* **fileSection**: Section inside the file where the sequences are stored. We suggest to use "sequences". If empty the root section is used.

### attachConfigFileToReloaderLater
    public void attachConfigFileToReloaderLater(Plugin plugin, LibSequenceToken ownerToken, String fileName,
        String fileSection)

The same, but loads the sequences one minecraft tick later. This is needed only for server start to take care that all custom actions are loaded before the sequences perform their syntax check.

### partialReloadFromConfigFile
    public int partialReloadFromConfigFile(LibSequenceToken ownerToken)
        throws LibSequenceException

Reload the sequences from a specific file.

### detachConfigFileFromReloader
    public void detachConfigFileFromReloader(LibSequenceToken ownerToken)
Remove a config file section from the reloader.

### registerReloader
    public void registerReloader(LibSequenceReloader newReloader)
Register an new Reloader. See the example below.

### unregisterReloader
    public void unregisterReloader(LibSequenceReloader oldReloader)
Unregister an existing Reloader.

### reload
    public int reload() throws LibSequenceException
Reloads all sequences. The return-value is the number of sequences loaded.

An exception is thrown if any of the section-reloads detect a failure (e.g. a syntax error in sequence definition).

# Events
An event is thrown after all sequences are reloaded

    LibSequenceReloadedEvent(LibSequenceActionValidator actionValidator, int count,
        boolean isPartial, LibSequenceException lastException)

# Examples
### File based sequences
Supposed you have developed a plugin called "xxx". For this plugin you already have an existing config file "config.yml". Now you add a section called "sequences" there and place a sequence called "test":

    sequences:
        test:
            1:
                action: broadcast
                message: This is a test

Now you want to add this file to the comfort configfile-reloader and start the sequence once.

    LibSequenceAPI lsAPI=LibSequenceProvider.getAPI();
    LibSequenceSequencer sequencerAPI=lsAPI.getSequencer();

    LibSequenceToken ownerToken = new LibSequenceToken();
    sequencerAPI.attachConfigFileToReloader(plugin, ownerToken, null, "sequences");

    sequencerAPI.executeOwnSequence(ownerToken, "test", null);

### Generic sequences
Supposed you have again a sequence called "test". But now instead of loading the sequence from file, you have already developed a function which creates the ConfigSection on demand, in our example we will name the function "createMyCustomConfigSection". Also you have an existing function "getMyOwnerToken" to get your Token. Now you want to attach the sequece to the reloader. Let's build the Reloader-Object first

    public class MyReloader implements LibSequenceReloader {

        protected LibSequenceReloaderHelper reloaderHelper;

        @Override
        public void setHelper(LibSequenceReloaderHelper reloaderHelper) {
            this.reloaderHelper = reloaderHelper;
        }

        @Override
        public int reload() throws LibSequenceException {
            LibSequenceConfigSection newConfigSection = createMyCustomConfigSection();
            reloaderHelper.setSection(myOwnerToken, newConfigSection);
            return newConfigSection.getSize();
        }

        @Override
        public void clear() {
            reloaderHelper.removeSection(getMyOwnerToken());
        }
    }

Now we can register this relaoder, load the sequence and start it:

    LibSequenceAPI lsAPI=LibSequenceProvider.getAPI();
    LibSequenceSequencer sequencerAPI=lsAPI.getSequencer();

    MyReloader myReloader = new myReloader();
    sequencerAPI.registerReloader(myReloader);
    sequencerAPI.reload();

    sequencerAPI.executeOwnSequence(getMyOwnerToken(), "test", null);

# Notes
1. The ConfigFile reloader does automatically load the sequences on attach. If you provide you own reloader, you must manually call "reload()"
2. If the LibSequenceProvider is set, the ConfigFile does automatically performs a "Plugin.reloadConfig()" before attaching or reloading. This is not done during startup to prevent a double-loading.

