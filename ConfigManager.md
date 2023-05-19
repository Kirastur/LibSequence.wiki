This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's ConfigManager.

# SequencerAPI

### setSection
    public void setSection(LibSequenceToken ownerToken, LibSequenceConfigSection newSection)
        throws LibSequenceConfigException
Add or replace a section. If in ConfigManager no section is associated with the given owner token, the section is added as new section. If the ownerToken already has a section associated, the old section is thrown away and replaced by the new one. This affects only new sequences, all existing running sequences will continue using the old sequence definition until they are finished.

This is the first API call you must perform. It creates a new section inside the ConfigManager. As a result, the callback procedure _createConfigSection_ is called so to the sequences get loaded for the first time.

If this function is called again with the same callback, it simply reloads the section. As a result, the current set of sequences is thrown away and a _createConfigSection_ is called to load the new sequences. Currently running sequences are still using the old config and will not get interrupted.

An exception is thrown if the new sequence definitions could not be loaded, e.g. if they contain a syntax error.

### unregisterSection
    public void unregisterSectionLibSequenceToken ownerToken) throws LibSequenceConfigException
This removes the section from ConfigManager. All sequences of this sections become invalid. This is only used if your 3rd-party-plugin wants to perform a manual cleanup.

An exception is thrown if the section could not be removed, e.g. if it does not exists.

### hasSection
    public boolean hasSection(LibSequenceToken ownerToken)
Check of the given ownerTpken has already a section associated.

### findOwnSection
    public LibSequenceConfigSection findOwnSection(LibSequenceToken ownerToken)
Get the section associated with the given ownerToken.


### getSecurityToken
    public String getSecurityToken (LibSequenceToken ownerToken, String sequenceName) throws LibSequenceConfigException
With this function you can request a security token. Then you can handover this token to another plugin. With this SecurityToken that plugin can start the sequence even if he has no knowledge about the ownerToken.

An exception is thrown if the sequence with the given name does not exists in your section. This can happens if the sequence is not loaded due to a syntax error.

### hasForeignSequence
    public boolean hasForeignSequence(LibSequenceToken securityToken)
This simply validates if a given security token is valid, this means if it fits to one sequence, regardless of the sequence owner or the section where it is contained in.

### hasOwnSequence
    public boolean hasOwnSequence(LibSequenceToken ownerToken, String sequenceName)
Checks if the section contains a sequence with the given name. Please remember: Sequences with syntax error or which are not executable for any reason are not listed anywhere, so this is a valid mechanism to check if a session was loaded properly before using it.

### getSequenceNames
    public Set<String> getSequenceNames(LibSequenceToken ownerToken) throws LibSequenceConfigException
Returns a list of all valid sequences contained in the section.

An exception is thrown if you not have successfully loaded the sequences before.

### preregisterSection
    public void preregisterSection(LibSequenceToken ownerToken, String sectionName)
Register an empty session. This is normally done, if you need a section-object (e.g. for directory registrations) but want to fill the section with sequences later. If a section for the ownerToken already exists, nothing is changed.

This function is needed in some circumstances if you wan to publish your sequences in a directory.

# Exception
A _LibSequenceConfigException_ contails the following information:

* String sectionName
* String sequenceName
* int stepNr
* LibSequenceConfigErrors errorCode

and also the properites inherited from LibSequenceException (errorDetailText, cause). The LibSequenceException "contextName" is automatically build from _sectionName_, _sequenceName_ and _stepNr_.

# Error Codes
The following errorCodes are defined:

* LSCERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSCERR_USER_DEFINED_ERROR ("User defined error")
* LSCERR_ACTION ("Error within action")
* LSCERR_KEY_SYNTAX_ERROR ("Syntax error in key")
* LSCERR_MISSING_ACTION ("Action is missing or empty")
* LSCERR_WAIT_NOT_NUMERIC ("Wait is not numeric or not in range")
* LSCERR_STEP_ENUM ("Error in step enumeration")
* LSCERR_SEQUENCE ("Cannot identify sequence")
* LSCERR_SECTION_NOT_FOUND ("Section not found")
* LSCERR_SECTION_ALREADY_EXISTS ("Section already exists")
* LSCERR_NO_CONFIGSECTION("Section not found in configfile or YAML syntax error"),
* LSCERR_NO_CONFIGFILE ("File not found")
* LSCERR_SECTION_GENERATION_ERROR ("Cannot get section generation data")
* LSCERR_NOT_AUTHORIZED ("Unauthorized access")
