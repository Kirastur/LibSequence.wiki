The SyntaxManager performs a syntax validation on newly loaded sequences. Please see [[Syntax Validator]] for a detailed decription of the functionallity.

# Mode of operation
The Syntax Validation is done via the _LibSequenceActionValidator_ object, which is used during sequence load. Every time a section reload is requested, the ConfigManager creates a new LibSequenceActionValidor and calls the **callback** "createConfigSection" function. The callback now creates a new section by using e.g.

    return new LibSequenceConfigSection(this, actionValidator, plugin.getConfig().getConfigurationSection("sequences")

During this constructor the sequence definition is read from file and the actionValidator is used to perform the syntax validation of each step.

If all is ok, the new section object is returned to the _callback_ and then back to the _reload_. The reload removes the old section and put the new section in place.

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






