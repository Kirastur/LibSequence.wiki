# Overview
Custom Actions are the mostly used way to extend the functionallity of LibSequence. 

Each step in a sequence is associated with an action. On the other way, if an action is executed it has exact one sequence-step where he can collect the attribues from.

# Creating you own action
You have to write an object which implements _LibSequenceAction_. Then you must implement the following functions:

    public void onInit(LibSequenceRunningSequence sequence);
    public void onCancel(LibSequenceRunningSequence sequence);
    public void onFinish(LibSequenceRunningSequence sequence);
    
    public boolean skipAttributeVerification();
    public boolean hasInclude();
    public boolean hasCheck();
    public Set<String> getRequiredAttributes();
    public Set<String> getOptionalAttributes();
    
    public void validateSyntax(LibSequenceConfigStep configStep) throws LibSequenceException;
    public void validateAuthorization(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep) throws LibSequenceException;
    
    public void execute(LibSequenceRunningSequence sequence, LibSequenceConfigStep configStep) throws LibSequenceException;

All of these functions are described in the chapter about the [[ActionManager]].

## onInit, onCancel, onFinish
This is only a notification that a new sequence has started, cancelled or finished. These functions is called regardless if the newly started sequence contains you custom action or not. In most cases you can simply return here.

### skipAttributeVerification
It's best to return FALSE here, so you cou can get the advantage of the automatic Syntax Validator

### hasInclude, hasCheck
As long as you do not use IncludeManager resp. CheckManager functionallity, you should return FALSE here. If you return TRUE you inform the SyntaxValidator that he should accept attributes reported by the IncludeManager resp. CheckManager ("include_*" resp "check_*").

### getRequiredAttributes, getOptionalAttributes
Here you should return all of the attributes you are using.
Then you can rely during execution that all required attributes are present, and no wrong or mistyped attribute has sneaked in.

### validateSyntax
If you do not have any individual checks which should be performed on load, you can saftely return here. Otherwise if your individual validation fails, you must throw a LibSequenceAction Exception.

### validateAuthorization
As long as your custom action is usable for everyone, you can saftely return here. Otherwise you must perform your individual authorization validation here and throw a LibSequenceAction exception on deny. (Please see below for more information).

### execute
After all checks are done, this is the function you must implement to execute the action.



### checkSyntax
    public LibSequenceActionResult checkSyntax(LibSequenceConfigStep configStep)
A syntax check is alway done when the sequence is loaded or reloaded from config, an before every sequence-start. A sequence can only start if the syntax check for all steps results TRUE.

So in the simpliest way you can just return TRUE here if your action has no specific syntax requirements.

### isAuthorized
    public boolean isAuthorized(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep)
We think you normally write a public action, which means every one can use your custom action in their sequences. In this case the action is authorizied for all access and you can simply return TRUE here.

If you want to limit your action, you can implement a verification here. For example, your Plugin creates an UUID _using UUID.randomUUID().toString()_ and store this UUID in your action object.

If your plugin wants to start a sequence including a protected action, it uses _addAuthorizationKey(String newKey)_ to attach the UUID to the [[runOptions]].

Now you can implement the isAuthorized in that way that it tests if the given [[runOptions]] contains the UUID. The [[runOptions]] has implemented a function _verifyAuthorizationKey(String keyToCheck)_ to perform this check for you.Here an example:

    @Override
    public boolean isAuthorized(LibSequenceRunOptions runOptions, LibSequenceConfigStep configStep) {
        return runOptions.verifyAuthorizationKey(myUUID);
    }
	
### doExecute
    public LibSequenceActionResult doExecute(LibSequenceRunningSequence sequence, LibSequenceConfigStep configStep)
After all checks are done, this is the function you must implement to execute the action.

### onInit
    public void onInit(LibSequenceRunningSequence sequence)
This is only a notification that a new sequence has started. This function is called regardless if the newly started sequence contains you custom action or not. In most cases you can simply return here.

### onCancel
    public void onCancel(LibSequenceRunningSequence sequence)
This is only a notification that a running sequence has been cancelled. This function is called regardless if the sequence contains you custom action or not. In most cases you can simply return here.

### onFinish
    public void onFinish(LibSequenceRunningSequence sequence)
This is only a notification that a running sequence has been finished. This function is called regardless if the sequence contains you custom action or not. In most cases you can simply return here.

We can guarantee that you receive either an onCancel or onFinish for every running sequence.

# Accessing attributes
As you remember, the name/value pairs associated with the sequence-sep are called _attributes_. Most actions need some attributes to do their work, e.g. a broadcast-action needs the messagetext it should send to all players. In the _doExecute_ funtion you get the _configStep_-object which contains all information about the current step. You can use the following functions to query the step:

### getValue
    public String getValue(String keyName)
Queries an attribute value by the given name. If the attribute does not exists, the return is _null_.

### getValueLocalized
    public String getValueLocalized(String keyName, String locale)
Queries an attribute value by the given name. We have implemented a [[Multilanguage]] feature, so you can define a messagetext in different languages. The _locale_ can be taken from the player's object. Here an example:

    Player player = (Player)runOptions.getInitiator();
    messageText = configStep.getValueLocalized("message", player.getLocale());

If no localized attribute is found, the normal attribute is taken. If this does also not exists, this function returns _null_.

### getKeys
    public Set<String> getKeys()
Returns a list with all attribute keys contained in the step.

# Accessing the running sequence
The runningSequence object act as an interface between your action and the LibSequence backend. You can use the following functions to access spefiec services provided by LibSequence:

### getName
    public String getName()
Get the sequence name.

### getStepNr
    public int getStepNr()
Get the step number you are currently in.

### getRunOptions
    public LibSequenceRunOptions getRunOptions()
Get the [[runOptions]] for the runnung sequence.

### getPlugin
    public Plugin getPlugin()
Get the micecraft plugin for the running sequence. The plugin is taken from the [[Callback]]-object of the sequence-starter.

### resolvePlaceholder
    public String resolvePlaceholder(String messageText)
Use the [[PlaceholderManager]] th resplve [[Placeholders]].

### resolveCondition
    public boolean resolveCondition(String conditionText)
Resolve [[Conditions]] using the [[ConditionManager]].

### performChecks
    public LibSequenceCheckResult performChecks(LibSequenceConfigStep configStep)
Perform [[Checks]] using the [[CheckManager]].

### performIncludes
    public LibSequenceIncludeResult performIncludes(LibSequenceConfigStep configStep)
Create an [[Includes]]-list using the [[IncludeManager]].

### cancel
    public void cancel()
Cancel the current sequence.

# Accessing runOptions
The runOptions can be accessed using _runningSequence.getRunOptions()_. Please see the dedicated [[runOptions]] chapter for more information about this object.

# Result (Return values)
The results you must return are described in s separate chapter [[Error Handling]].
