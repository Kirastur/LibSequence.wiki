The runOption defines additional options for sequence execution.

### addPlaceholder
    public void addPlaceholder (String name, String value)
Add a Placeholder. The action can lateron call "resolvePlaceholder" to replace a placeholder with a given value. Please see the chapter [[Placeholders]] for more information.

### setInitiator
    public void setInitiator(CommandSender initiator)
Sets the initiator of a sequence. This automatically creates the two predifined placeholders %NAME% and "%PLAYER%.

Together with the "initiator" attribute of the "command"-action you can control in which context the command should be executed.

The "check" action performs its checks against the given initiator.

### setSingleton
    public void setSingleton(boolean singleton)
A sequence set to Singleton can run only once at the same time.

### addAuthorizationToken
    public void addAuthorizationToken(LibSequenceToken newToken)
Set an authorizationToken. It is used by some actions to verify that the sequence is allowed to use this action. 

### setLogger
    public void setLogger(LibSequenceLogger logger)
Set a new [[logger]].

