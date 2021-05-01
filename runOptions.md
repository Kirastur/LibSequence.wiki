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

### addAuthorizationKey
    public void addAuthorizationKey(String newKey)
Set an authorization key. An authorization key is normally gnerated using "UUID.randomUUID().toString()". It can be useded lateron by the action "isAuthorized" function to verify that the sequence is allowed to use this action.
