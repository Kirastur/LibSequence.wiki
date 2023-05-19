This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's ActionManager. Please see [[Custom Actions]] for more information about writing you own custom actions.

# SequencerAPI
### registerAction
    public LibSequenceActionResult registerAction(String actionName, LibSequenceAction action)
       throws LibSequenceActionException
Register a new action. The _actionName_ will be the value of the "action" attribute in a sequence step. The _action_ is the object handling the action. There is no way to remove an action once it was registered.

An exception is thrown if the action could not be registered e.g. because the actionName is already in use.

# LibSequenceAction Interface
The LibSequenceAction is an abstract interface which defines an action. To define your own action, you must implement the following functions:

### onInit
    public void onInit(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is started, regardless if this sequence contais a step with this action or not.

### onCancel
    public void onCancel(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is cancelled, regardless if this sequence contains a step with this action or not.

### onFinish
    public void onFinish(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is regular finished, regardless if this sequence contains a step with this action or not.    

_It is guaranteed that you receive either an onCancelor onFinish callback at the end of every sequence._

### skipAttributeVerification
    public boolean skipAttributeVerification()
The [[SyntaxManager]] performs some basic validations on each step, e.g. for required and optional attributes. If you want to disable this check, return _true_ here. Otherwise use _false_ is you want normal syntax validation.

### hasInclude
    public boolean hasInclude()
Return _true_ here is your action is using includes, so the SyntaxManager will accept include-attributes here. Otherwise return _false_.

### hasCheck
    public boolean hasCheck()
Return _true_ here is your action is using checks, so the SyntaxManager will accept check-attributes here. Otherwise return _false_.

### getRequiredAttributes
    public Set<String> getRequiredAttributes()
You should return here a list of required attributes. If one of these attributes is missing in the Sequence Step, the SyntaxManager will handle this as a syntax error.

### getOptionalAttributes
    public Set<String> getOptionalAttributes()
You should return here a list of optional attributes. If the Syntax Manager finds an attribute in the Sequence Step which is not required and and not optional (and not belongs to include or check), the SyntaxManager will handle this as a syntax error.

### validateSyntax
    public void validateSyntax(LibSequenceConfigStep configStep) throws LibSequenceException
The sequences are validated during load. If the ActionManager wants the action to validate a specific step, the ActionManager calls this procedure. Now the ActionManager expects that the action-object do action specific validations. The standard validation process performed by the [[SyntaxManager]] is done before, so you do not need to care about it. You must throw an Exception if the step is invalid.

In most circumstances you will just return here.

### validateAuthorization
    public void validateAuthorization(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep)
        throws LibSequenceException
Normally, an action can be used by all sequences. But sometimes you need to restrict the sequences who can use a specific action, e.g. limit the use of an action to sequences delivered with the action-owner plugin. Before a sequence is executed, the RunManager checks all steps if the action is allowed to execute. Normally this validation would simply return , but it could also call e.g. "runOptions.verifyAuthorizationToken" to check if the owner has a Token for the action. You must throw an exception if you do not permit the execution of this action here.

**Important:** The difference between validateSyntax and validateAuthorization is that validateSyntax is called on sequence load, and validateAuthorization on sequence start.

### execute
    public void execute(LibSequenceRunningSequence sequence, LibSequenceConfigStep configStep)
        throws LibSequenceException;
This method is called when a sequence reaches a step where the action name matches the registered name for this action handler.
Now the ActionManager expects that the action-object handles the action.

You must throw an exception if there is any error during action execution. The sequence will report this via the callback-object, wait for the "wait-after-action" time and jumpover to the next step.

# Remarks

* The action-object can access the _runOptions_ by using "sequence.getRunOptions()"
* The action.object can access the _logger_ by useing "sequence.getRunOptions().getLogger()"
* The action-object can test a condition by using "sequence.resolveCondition(String conditionText)"
* The action-object can call the Placeholder resolver by using "sequence.resolvePlaceholder(String messageText)"
* the action-object can perform placeholders also for other players by using "resolvePlaceholderForOtherPlayer(.."
* The action-object can get a player-list by analyzing the includes_* using "sequence.performIncludes(LibSequenceConfigStep configStep)"
* The action-object can perform a check like the check-action by using "LibSequenceCheckResult performChecks(LibSequenceConfigStep configStep)"
* The action-object can test for an authorization key by using "verifyAccess(LibSequenceCallback callbackToCheck)"
* There is no need for the action-object to call the chain-resolver, because chains are resolved on sequence start
* It is intended that the action-object does not have access to the complete sequence, the runManager or the sequence owner's callback-object

# Exceptions
If something unexpected happens during action validation and execution, a LibSequenceActionException is thrown. You can throw an exception in one of the following ways:

    public LibSequenceActionException(String contextName, LibSequenceActionErrors errorCode, String errorDetailText)
    public LibSequenceActionException(String contextName, LibSequenceException cause)
    public LibSequenceActionException(String contextName, LibSequenceActionErrors errorCode, String errorDetailText, Throwable cause)

A LibSequenceActionException contails the following information:

* LibSequenceActionErrors errorCode

and also the properites inherited from LibSequenceException (errorDetailText, cause). The LibSequenceException "contextName" is here used as _actionName_.

# Error Codes
The following errorCodes are defined:

* LSAERR_JAVA_EXCEPTION (LibSequenceException.JAVA_EXCEPTION)
* LSAERR_USER_DEFINED_ERROR ("User defined error")
* LSAERR_ACTION_NOT_FOUND ("Action not found")
* LSAERR_ACTION_ALREADY_EXISTS ("Action already exists")
* LSAERR_SYNTAX_ERROR ("Syntax error")
* LSAERR_WRONG_INSTANCE ("Step belongs to another instance")
* LSAERR_NOT_AUTHORIZED ("Action is not authorizied")
* LSAERR_UNKNOWN_VALUE ("Unknown value")


