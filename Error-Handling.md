# Exceptions
Every time an error occured, a **LibSequenceException** is thrown. Most Managers define their own child-object from this (e.g. LibSequenceConfigException, LibSequenceRunException etc.). The derivations are described in the chapter of each Manager. Here we will discuss the general functionallity of the LibSequenceException.

# Elements
Each LibSequenceExceptions carries the following information:

### contextName
    public String getContextName()
The contextName is used in different ways for the different managers. The ActionManager stores here the name of the action, while on the other hand the RunManager stores the sequence name and the step number the running sequence is currently in.

### errorName
    public String getErrorName()
This contains a textual representation of the error, mostly the text defined together with the errorCode of each Manager, e.g. "Required attribute is missing".

### errorDetailText
    public String getErrorDetailText()
This contains additional information about the error, e.g. the original string which fails to be parsed as an integer.

# Cascaded Exceptions
It is normal that Exceptions are cascaded. Let's have an example. You define a "check_region", but the region does not exists in WorldGuard. The cascade is now:

RunManager => ActionManager => CheckManager => IntegrationManager => WorldGuard

Every manager enrich the exception with his own information about the error, e.g. sequence name and step from the runmanager.

If for example in our demo Ragnarök plugin the region is missing, the complete exception text would be:

    shutdown Step 1: Action error >>> check: Check error >>> check_region: Integration call error >>> WorldGuard: region not found: ragnarok

# Functions
In addition to the functions mentioned above you can query every LibSequenceExeptions with the following functions:

### getTitle
    public String getTitle()
Gets a generic title for the exception, e.g. "Config error" or "Syntax error".

### getMessageCascade
    public String getMessageCascade()
This function returns a string containing all information from the exception and the child exception ("cause"), like the example above.

### hasJavaException
    public boolean hasJavaException()
This is true, if the root cause of the exeption is a Java-Exception. It is false if the complete cascade only contains other LibSequenceException elements.

# Error handling during sequence execution
If an exception occures during sequence execution, there is no "caller" we can handover the exeption to. Instead the LibSequence calls a special funtion inside the _callback_.

    public void onExecutionError(LibSequenceRunningSequence secuence, LibSequenceRunException e)

Now the calback is responsibe for dealing with this exception. For example he can printout the messageCascade to the server console:

    plugin.getLogger().warning(e.getMessageCascade());
        if (e.hasJavaException()) {
            e.printStackTrace();
        }
    }

**Hint:** LibSequenceExceptions itself do not create a stack trace.
