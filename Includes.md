Some actions (like _notify_ and `title`) act on a list of players, not only ona single player. These actions use "includes" to buildup the player-list.

## include_region
    include_region: <WorldGuard Region Name>
Add all players which are crurrently staying inside the given WorldGuard region. This check is only avail if LibSequence has detected the WorldGuard Plugin at system-start.

## include_permission
    include_permission: <permission>
Add all players with the given permission. The check is done using the normal minecraft permission system, so all features of the permission system like OP or permission groups are restpected.

## include_console
    include_console: <condition>
If the _condition_ returns true, the server console ("CONSOLE") ist added to the list. You can just say "yes" here, or you can write a more sophisticated _condition_ including placeholders. Please see [[Conditions]] for more information.

## include_operator
    include_operator: <Condition>
If the _condition_ returns true, all players with OP status are added. OP is testet on both: standard minecraft OP and LuckPerms auto-op ("luckperms.autoop").

For the _condition_ you can just say "yes" here, or you can write a more sophisticated condition including placeholders. Please see [[Conditions]] for more information.

## include_initiator
    include_initiator: <Condition>
If the _condition_ returns true, the initiator ist added to the list. The initiator is the player, item, block or console who started the sequence. If the chain resolver is active, the initiator is the real player triggering the sequence (e.g. Player => Button => CommandBlock => Sequence).

You can just say "yes" here, or you can write a more sophisticated _condition_ including placeholders. Please see [[Conditions]] for more information.

## include_condition
    include_condition: <Condition>
This rule cycles through all players and evaluates the condition for EVERY player. If the condition is true for this player, the player is added.
This include is designed for use with a dynamic condition, e.g. a condition containing placeholders. The condition is true, if the value is "yes" or "true", or if numeric >= 1.0 (after placeholder replacement).

## include_list
    include_list: <List of player-names>
Include all players from the given list. The player-names must be separated by ", ". If the list is empty after plaxeholder-replacement, n player is added by this rule.

## include_all
