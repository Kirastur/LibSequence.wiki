The SyntaxManager performs a syntax validation on newly loaded sequences. Please see [[Syntax Validator]] for a detailed decription of the functionallity.

# Mode of operation
The Syntax Validation is done via the _LibSequenceActionValidator_ object. The ActionValidator also binds the sequence to a specific LibSequence instance. It can be requested by the folling sequencerAPI funtion 

    public LibSequenceActionValidator getActionValidator()

This ActionValidator is needed to create a new ConfigSection object. The ActionValidator carries the Syntax Check, so during creation the ConfigSequence can the syntax of each step against the registered actions and so on.

    public LibSequenceConfigSection(LibSequenceToken ownerToken, LibSequenceActionValidator actionValidator,
        String sectionName, ConfigurationSection config)

If the [[ReloadManager]] is used to load and reload the sequences, the Reloader is performing the creation of the LibSequenceConfigSection object and takes care abot the ActionValidator.

If section creation failes (e.g. because the actionValidator has thrown an Exception), the exception is escalated to the _reload_. The reload leaves the old section untouched and handover the exception to the caller. Now the caller has to deal with it (see [[Error Handling]]).

The syntax manager is not customizable.

# Exception
If during Syntax validation a syntax error is detected, a _LibSequenceSyntaxException_ is thrown. In addition to the inherited information from LibSequenceException (contextName, errorDetailText) the following information is added:

* LibSequenceSyntaxErrors errorCode

# Error Codes
The following errorCodes are defined:

* LSYERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSYERR_USER_DEFINED_ERROR ("User defined error")
* LSYERR_UNKONWN_ATTRIBUTE ("Unknown attribute")
* LSYERR_REQUIRED_ATTRIBUTE_MISSING ("Required attribute is missing")
* LSYERR_VALUE_MISSING ("Value is missing")
