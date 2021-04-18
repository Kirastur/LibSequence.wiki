# Placeholder Overview
During sequence start, you can define placeholders. Placeholders are a set of name/value pairs. Each name will be replaced with its value during execution. The placeholder must be framed by % characters. It is the job of the action to define, which attributes are inspected by the placeholder resolver. They are evaluated when the sequence reaches the step.

Example:

    message: You have earned %NUMBER% coins

can resolve to:

    message: You have earned 2 coins

_**Hint:** If the parser gets in conflict with the placeholder brackets, you can frame the complete message with quotation marks ""._

# Internal Placeholders
###  Predefined Placeholders
If you set an initiator (CommandSender) in the runOptions, the system will automatically set the following placeholders:

    NAME: <The name of of the CommandSender object, e.g. Player Name>
    PLAYER: <If the CommandSender is a player, this is the Displayname. For other objects, it is the same as NAME>

### Custom Placeholders
Additional Placeholders can be set set at sequence-start using the _runOptions_. Please see the SequenceAPI for more information.

# PlaceholderAPI
If PlaceholderAPI is installed, the placeholder resolver tries to resove the strings using the PlaceholderAPI. Local definded placeholders take precedence over PlaceholderAPI.
