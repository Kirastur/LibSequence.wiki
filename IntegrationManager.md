The IntegrationManager is responsible for the links to other plugins. Currently the following Plugins are supported:
* WorldGuard
* PlaceholerAPI

# Validation
The links are established at sequencer initialization. You can query the link state with the following functions:

### hasIntegrationWorldguard
    public boolean hasIntegrationWorldguard()
Returns _true_ if WorldGuard is detected. The "check" action can use the "check_region" Attribute to verify if the player stays inside the given region.

### hasIntegrationPlaceholderAPI
    public boolean hasIntegrationPlaceholderAPI()
Returns _true_ if PlaceholderAPI is detected. The Placeholder resolver can use the PlaceholderAPI to resolve foreigen %...% placeholders.

# Using integrations in custom actions
The links to other plugins are hardcoded in LibSequence and you cannot use them directly.




