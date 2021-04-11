The PlaceholderManager treats the resolvement of placeholders. For this it manages a list of resolvers. Together with LibSequence there are two out-of-the-box resolvers included:

* Local Placeholders (defined in the runOptions)
* PlaceholderAPI

You can add additional resolvers by using the following API-Command:

### `public void registerPlaceholder(LibSequencePlaceholder placeholder)`
This function registers a new placeholder resolver. 
Defining new resolvers is not covered by this documnetation. Please see the source-code at Github.