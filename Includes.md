Some actions (like _notify_ and `title`) act on a list of players, not only ona single player. These actions use "includes" to buildup the player-list.

## include_region
    include_region: <WorldGuard Region Name>
Adds all players which are crurrently staying inside the given WorldGuard region. This check is only avail if LibSequence has detected the WorldGuard Plugin at system-start.

## include_permission
Adds all players with the given permission. The check is done using the normal minecraft permission system, so all features of the permission system like OP or permission groups are restpected.

## include_console
    include_console: <Condition>
If the condition returns true, the server console ("CONSOLE") ist added to the list. You can just use "yes" here, or you can write a more sophisticated condition including placeholders. Please see [[Conditions]] for more information.

## include_operator
    include_operator: <Condition>
If the condition returns true, all players with OP are added. OP is testet on 


include_initiator



include_condition

include_list

include_all