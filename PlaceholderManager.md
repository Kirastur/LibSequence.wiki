# Overview
The PlaceholderManager treats the resolvement of [[Placeholders]]. For this it manages a list of resolvers. Together with LibSequence there are two out-of-the-box resolvers included:

* Local Placeholders (defined in the runOptions)
* PlaceholderAPI

The PlaceholderAPI is only avail if the placeholder plugin is detected at system-start.

# Using placeholders in custom actions
If you want to develope a custom action, you must be aware that the action itself is responsible for resolving the placeholders for its attributes. This can be done normally by calling the _runningSequence_-object with the string you want to resolve:

	public String resolvePlaceholder(String messageText)

# Developing your own placeholders-resolver

You can add additional resolvers by using the following API-Command:

### registerPlaceholder
    public void registerPlaceholder(LibSequencePlaceholder placeholder)
This function registers a new placeholder resolver. 
Defining new resolvers is not covered by this documnetation. Please see the source-code at Github.

# Exception
If something unexpected happens during placeholder replacement, a _LibSequencePlaceholderException_ is thrown. It contails the following information:

* String playerName
* String messageText

and also the properites inherited from LibSequenceException (errorDetailText, cause). The LibSequenceException "errorDetailText" is automatically build from _playerName_ and _messageText_. The LibSequenceException "contextName" is here used as the name of the placeholder-resolver.
