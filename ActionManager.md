This chapter describes the procedures insde the SequencerAPI witch are communicating with the LibSequence's ActionManager.

# API-Calls
### `public LibSequenceActionResult registerAction(String actionName, LibSequenceAction action)`
Register a new action command. The _actionName_ is the value of the "action" attribute in a sequence step.  the _action_ is the object handling the action. There is no way to remove an action once it was registered.

# LibSequenceAction Object
The LibSequenceAction is an abstract interface which defines an action. You must implement the following functions:

### `public void onInit(LibSequenceRunningSequence sequence)`
This procedure is called every time a sequence is started, regardless if this sequence contais a step with the associated action or not.

### `public void onCancel(LibSequenceRunningSequence sequence)`
This procedure is called every time a sequence is cancelled, regardless if this sequence contais a step with the associated acion or not.

### `public void onFinish(LibSequenceRunningSequence sequence)`
This procedure is called every time a sequence is regular finished, regardless if this sequence contais a step with the associated acion or not.    

_It is guaranteed that you receive either a Cancelled or Finished callback at the end of every sqeuence._

### `public LibSequenceActionResult checkSyntax(LibSequenceConfigStep configStep)`
The sequences are checked during load. If the ActionManager wants the action to check a specific step, the ActionManager calls this procedure. Now the ActionManager expects that the action-object checks the step-data, e.g. if all needed Attribues are filled out. For Return-Values please see the chapter _Error-Handling_.

### `public boolean isAuthorized(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep)`
Normally, an action can be used by all sequences. But sometimes you need to limit the sequences who can use a specific action, e.g. limit the use of an action to sequences delivered with the action-owner plugin. Before a sequence is executed, theRunManager checks all steps, if the action is allowed to execute. Normally the isAuthorozied would simply return "TRUE", but it could also call "runOptions.verifyAuthorizationKey" to check if the owner has a key for the action.

### `public LibSequenceActionResult doExecute(LibSequenceRunningSequence sequence, LibSequenceConfigStep configStep)`
This method is called when a sequence reaches a step where the action name matches the registred name for this action handler.
Now the ActionManager expects that the action-object handles the action. For Return-Values please see the chapter _Error-Handling_.

**Remarks:**

* The action-object can access the _runOptions_ by using "sequence.getRunOptions()"
* The action-object can call the Placeholder Resolver by using "sequence.resolvePlaceholder"
* It is intended that the action-object does not have access to the complete sequence, the runManager or the sequence owner's callback-object
* _In one of the next versions we will make the plugin-object accessable for actions so they can execute Bukkit-Operations in the context the sequence is running in._

