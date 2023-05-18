# Inculde-rules
Some actions (like _notify_ and _title_) act on a list of players, not only on a single player. These actions use "includes" to buildup the player-list.

## include_region
    include_region: <WorldGuard Region Name>
Add all players which are crurrently staying inside the given WorldGuard region. This check is only avail if LibSequence has detected the WorldGuard Plugin at system-start. Together with the inverse operator "!" it adds all players _outside_ the region.

## include_permission
    include_permission: <permission>
Add all players with the given permission. The check is done using the normal minecraft permission system, so all features of the permission system like OP or permission groups are respected. Together with the inverse operator "!" it adds all players _not_ having the permission.

## include_console
    include_console: <condition>
If the _condition_ returns true, the server console ("CONSOLE") ist added to the list.

You can just say "yes" here, or you can write a more sophisticated _condition_ including placeholders. Please see [[Conditions]] for more information.

The inverse operator "!" only inverts the condition, not the player-list.

## include_operator
    include_operator: <Condition>
If the _condition_ returns true, all players with OP status are added. OP is tested on both: standard minecraft OP and LuckPerms auto-op ("luckperms.autoop").

For the _condition_ you can just say "yes" here, or you can write a more sophisticated condition including placeholders. Please see [[Conditions]] for more information.

The inverse operator "!" only inverts the condition, not the player-list.


## include_initiator
    include_initiator: <Condition>
If the _condition_ returns true, the initiator ist added to the list. The initiator is the player, item, block or console who started the sequence. If the chain resolver is active, the initiator is the real player triggering the sequence (e.g. Player => Button => CommandBlock => Sequence).

You can just say "yes" here, or you can write a more sophisticated _condition_ including placeholders. Please see [[Conditions]] for more information.

The inverse operator "!" only inverts the condition, not the player-list. If the initiator is not set in the runOptions, nothing is added.

## include_condition
    include_condition: <Condition>
This rule cycles through all players and evaluates the condition for EVERY player. If the condition is true for this player, the player is added.
This include is designed for use with a dynamic condition, e.g. a condition containing placeholders. The condition is true, if the value is "yes" or "true", or if numeric >= 1.0 (after placeholder replacement).

Please see [[Conditions]] for more information.

The inverse operator "!" acts on every single player while checking if he meets the condition.


## include_list
    include_list: <List of player-names>
Include all players from the given list. The player-names must be separated by ","or ";" or " ". If the list is empty after placeholder-replacement, no player is added by this rule. The inverse operator "!" inverts the complete list (all online players not on the list are added).

## include_world
    include_world: <Worldname>
Include all players in the given world, e.g. "world", "world_nether" or "world_the_end".

## include_all
    include_all: <Condition>
if the Condition is true (e.g. set to "yes"), all players are added. This is usefull, if you want to substract specific players using the "-" operator.


# Operators
## Exclude: "-"
This operator excludes the player given by this rule from the include-list.

    include_all: yes
    include_list: "-Peter, Paul, Marry"
In this example, all players are added to the list and then the three players with the given names are removed. The "-" affects the whole list, not only "Peter".

The order of the rules is not relevant, any exclude takes always precedence over any other include. 

## Inverse: "!"
This operator inverts the content of the rule.

    include_permission: "!ragnarök.acolyte"
In this example, all players, who do NOT have the "ragnarök.acolyte" permission, are added.

# Example
    include_permission: "ragnarök.acolyte"
    include_region: "-!ragnarok"
As a result: only players who have the "ragnarök.acolyte" permission AND stay inside the ragnarok-region are taken (because players not in the ragnarok-region are excluded).

# Hints
1. If the config parser has problems with "-" or "!", you can enclose the complete value-string in quotation marks "".
2. If you use both operators, the "-" must be the first one.
3. If you use operators together with a list, the whole list is affected. You cannot invert or exclude individual list-elements.
4. You can't have more includes of the same type in the same action. Please use two actions instead.
5. Even if a player is included by more than one includes, he is handled only once.


