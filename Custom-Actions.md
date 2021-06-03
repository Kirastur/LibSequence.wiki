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

We can guarantee that you receive either an onCancel or onFinish for every running sequence.

### skipAttributeVerification
It's best to return FALSE here, so you cou can get the advantage of the automatic Syntax Validator

### hasInclude, hasCheck
As long as you do not use IncludeManager resp. CheckManager functionallity, you should return FALSE here. If you return TRUE you inform the SyntaxValidator that he should accept attributes reported by the IncludeManager resp. CheckManager ("include_*" resp "check_*").

### getRequiredAttributes, getOptionalAttributes
Here you should return all of the attributes you are using.
Then you can rely during execution that all required attributes are present, and no wrong or mistyped attribute has sneaked in.

### validateSyntax
If you do not have any individual checks which should be performed on load, you can saftely return here. Otherwise if your individual validation fails, you must throw a LibSequenceActionException.

### validateAuthorization
As long as your custom action is usable for everyone, you can saftely return here. Otherwise you must perform your individual authorization validation here and throw a LibSequenceAction exception on deny. (Please see below for more information).

### execute
After all checks are done, this is the function you must implement to execute the action.

# Generic implementation
To help you with developing your own action, we have created a very generic implementation of the Action interface **LibSequenceActionGeneric** with most of the parameters set to default values:

* onInit, onCancel, onFinish => simply ignore it and return
* skipAttributeVerification, hasInclude, hasCheck => false
* validateSyntax => simply return (no custom validations)
* validateAuthorization => use key-based authorization (see below)
* getRequiredAttributes, getOptionalAttributes => empty string list (no attributes)

You should overwrite the default functions if you want to customize them.

# Key-based authorization
To proteced your custom action, you can lock them with a key. Normally this key is created by your plugin using _UUID.randomUUID().toString()_ 

If you use the ActionGeneric template, you set the key during action creation:

    protected LibSequenceActionGeneric(String authorizationKey)

Lateron, if you want to start a sequence containing a private (locked) action, you place a copy of this authorization sting into the _runOption_-object by using _addAuthorizationKey(String newKey)_.

If now someone tries to start the sequence and has not placed the propper authorization key in his runOption-object, the start is denied with a LSRERR_ACTION_AUTH_FAILED LibSequenceRunException.

The runOptopns can store more than one authorization key, so a sequence can have more than one locked action with different authorization key each.

If you obmit the auhorizationKey during action creation or set it to "", the action is public.

# Accessing attributes
As you remember, the name/value pairs associated with the sequence-sep are called _attributes_. Most actions need some attributes to do their work, e.g. a broadcast-action needs the messagetext it should send to all players. In the _execute_ funtion you get the _configStep_-object which contains all information about the current step. You can use the following functions to query the step:

### findValue
    public String findValue(String keyName)
Queries an attribute value by the given name. If the attribute does not exists, the return is _null_.

### findValueLocalized
    public String findValueLocalized(String keyName, String locale)
Queries an attribute value by the given name. We have implemented a [[Multilanguage]] feature, so you can define a messagetext in different languages. The _locale_ can be taken from the player's object. Here an example:

    Player player = (Player)runOptions.getInitiator();
    messageText = configStep.findValueLocalized("message", player.getLocale());

If no localized attribute is found, the normal attribute is taken. If this does also not exists, this function returns _null_.

### getAttributeKeys
    public Set<String> getAttributeKeys()
Returns a list with all attribute keys contained in the step.

# Accessing the running sequence
The _runningSequence_ object acts as an interface between your action and the LibSequence backend. You can use the following functions to access spefiec services provided by LibSequence:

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
    public String resolvePlaceholder(String attributeName, String messageText) throws LibSequencePlaceholderException
Use the [[PlaceholderManager]] to resolve [[Placeholders]]. The _attributeName_ is only used to printout a meanful warning if not all placeholders could resolved via _callback.onPlaceholderWarn_.

### findValueLocalizedAndResolvePlaceholder
    public String findValueLocalizedAndResolvePlaceholder (
                            LibSequenceConfigStep configStep,
                            String attributeName, 
                            CommandSender target)
                         throws LibSequencePlaceholderException {
This Combo-Function perform three Steps at once:

* Get the locale if the target (CommandSender) is of Player. Target can be null to indicate that no localization should be used.
* Get a localized or normal value from config (configStep.getValueLocalized or configStep.GetValue)
* Resolve Placeholders for this value

### resolveCondition
    public boolean resolveCondition(String conditionText)
Resolve [[Conditions]] using the [[ConditionManager]].

### performChecks
    public booelan performChecks(LibSequenceConfigStep configStep) throws LibSequenceCheckException
Perform [[Checks]] using the [[CheckManager]].

### performIncludes
    public Set<CommandSender> performIncludes(LibSequenceConfigStep configStep) throws LibSequenceIncludeException
Create an [[Includes]]-list using the [[IncludeManager]].

### cancel
    public void cancel()
Cancel the current sequence.

# Accessing runOptions
The runOptions can be accessed using _runningSequence.getRunOptions()_. Please see the dedicated [[runOptions]] chapter for more information about this object.

# Exceptions
You shoud throw a LibSequenceActionException if your action cannot procees as usual.
The exceptions are described in a separate chapter [[Error Handling]].
