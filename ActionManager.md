This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's ActionManager.

# API-Calls
### registerAction
    public LibSequenceActionResult registerAction(String actionName, LibSequenceAction action)
Register a new action command. The _actionName_ is the value of the "action" attribute in a sequence step.  the _action_ is the object handling the action. There is no way to remove an action once it was registered.

# LibSequenceAction Object
The LibSequenceAction is an abstract interface which defines an action. To define your own action, you must implement the following functions:

### onInit
    public void onInit(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is started, regardless if this sequence contais a step with the associated action or not.

### onCancel
    public void onCancel(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is cancelled, regardless if this sequence contais a step with the associated action or not.

### onFinish
    public void onFinish(LibSequenceRunningSequence sequence)
This procedure is called every time a sequence is regular finished, regardless if this sequence contais a step with the associated acion or not.    

_It is guaranteed that you receive either a Cancelled or Finished callback at the end of every sqeuence._

### checkSyntax
    public LibSequenceActionResult checkSyntax(LibSequenceConfigStep configStep)
The sequences are checked during load. If the ActionManager wants the action to check a specific step, the ActionManager calls this procedure. Now the ActionManager expects that the action-object checks the step-data, e.g. if all needed Attribues are filled out. For Return-Values please see the chapter _Error-Handling_.

### isAuthorized
    public boolean isAuthorized(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep)
Normally, an action can be used by all sequences. But sometimes you need to restrict the sequences who can use a specific action, e.g. limit the use of an action to sequences delivered with the action-owner plugin. Before a sequence is executed, the RunManager checks all steps, if the action is allowed to execute. Normally the isAuthorozied would simply return "TRUE", but it could also call e.g. "runOptions.verifyAuthorizationKey" to check if the owner has a key for the action.

### doExecute
    public LibSequenceActionResult doExecute(LibSequenceRunningSequence sequence, LibSequenceConfigStep configStep)
This method is called when a sequence reaches a step where the action name matches the registred name for this action handler.
Now the ActionManager expects that the action-object handles the action. For Return-Values please see the chapter [[Error Handling]].

# Remarks

* The action-object can access the _runOptions_ by using "sequence.getRunOptions()"
* The action-object can get the Plugin by using "sequence.getPlugin()" (needed for some Bukkit-functions).
* The action-object can test a condition by using "sequence.resolveCondition(String conditionText)"
* The action-object can call the Placeholder resolver by using "sequence.resolvePlaceholder(String messageText)"
* The action-object can get a player-list by analyzing the includes_* using "sequence.performIncludes(LibSequenceConfigStep configStep)"
* The action-object can perform a check like the check-action by using "LibSequenceCheckResult performChecks(LibSequenceConfigStep configStep)"
* The action-object can test for an authorization key by using "verifyAccess(LibSequenceCallback callbackToCheck)"
* There is no need for the action-object to call the chain-resolver, because chains are resolved on sequence start
* It is intended that the action-object does not have access to the complete sequence, the runManager or the sequence owner's callback-object

