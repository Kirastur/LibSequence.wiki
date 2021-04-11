# Internal Placeholders
During sequence start, you can define placeholders. Placeholders are a set of name/value pairs. Each name will be replaced with its value during execution. The placeholder must be framed by % characters. It is the job of the action to define, which attributes are inspected by the placeholder resolver.

Example:

    message: You have earned %NUMBER% coins

can resolve to:

    message: You have earned 2 coins

# Predefined Placeholders
If you set an initiator (CommandSender) in the runOptions, the system will automatically set the following placeholders:

    NAME: <The name of of the CommandSender object, e.g. Player Name>
    PLAYER: <If the CommandSender is a player, this is the Displayname. For other objects, it is the same as NAME>

# PlaceholderAPI
If PlaceholderAPI is installed, the placeholder resolver tries to resove the string using the PlaceholderAPI. Local definded placeholders take precedence over PlaceholderAPI.
