This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's ConfigManager

### `public LibSequenceConfigResult addSection(LibSequenceCallback callback)`
This is the first API call you must perform. It creates a new section inside the ConfigManager. As a result, the callback procedure _createConfigSection_ is called so to the sequences get loaded for the first time.

### `public LibSequenceConfigResult reloadSection(LibSequenceCallback callback)`
This commands the ConfigManager to reload all sequences of the section. The target section is defined by it's callback object. As a result, the current set of sequences is thrown away and a _createConfigSection_ is called to load the new sequences. Currently running sequences are still using the old config and will not get interrupted.

### `public LibSequenceConfigResult removeSection(LibSequenceCallback callback)`
This removes the section from ConfigManager. All sequences of this sections become invalid. This is only used if your 3rd-party-plugin wants to perform a manual cleanup.

### `public String getSecurityToken (LibSequenceCallback callback, String sequenceName)`
With this function you can request a security token. Then you can handover this token to another plugin. With this SecurityToken that plugin can start the sequence even if he has no knowledge about the callback-object.

### `public boolean hasForeignSequence(String securityToken)`
This simply validates if a given security token is valid, this means if it fits to one sequence, regardles of the sequence owner or the section where it is contained in.

### `public boolean hasOwnSequence(LibSequenceCallback callback, String sequenceName)`
Checks if the section contains a sequence with the given name. Please remember: Sequences with syntax error or which are not executable for any reason are not listed anywhere, so this is a valid mechanism to check if a session was loaded properly before using it.

### `public Set<String> getSequenceNames(LibSequenceCallback callback)`
Returns a list of all valid sequences contained in the section.
