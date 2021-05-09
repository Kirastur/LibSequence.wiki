# Check-rules
Checks are done by the predefined "check" action. The "check" action tests, if the CommandSender (player) fulfills all of the given checks. If yes, the sequence will continue as normal. If not, the sequence prints out a deny-message to the CommandSender and terminates the sequence here.

## check_region
    check_region: <WorldGuard Region Name>
This rule tests, if the player stays inside a given WorldGuard region. This check is only avail if LibSequence has detected the WorldGuard Plugin at system-start.

## check_permission
    check_permission: <permission>
This rule tests if the player has the given permission e.g. "ragnarök.acolyte".

## check_condition
    check_condition: yes|true|<Numeric >= 1.0>
This is a very generic rule. It tests if the value is TRUE (by testing for the strings "yes" or "true") or is a numeric value greater or equal 1. This check is intended to use in conjunction with placeholders. 

### Example 1
If you use PlaceholderAPI you can e.g. check if the player has a given item:

    check_condition: "%checkitem_mat:STONE%"

### Example 2
If you want the sequence should stop if there are less than 10 players on the server:

    check_condition: "%math__{playerlist_online,normal,yes,amount}-9%"

Please frame the value with quotation marks "". You must load the appropriate PlaceholderAPI modules for the examples to get work.

**Important:** You can't have more checks of the same type in the same "check"-action. Please use two "check"-actions instead.

## check_sendertype
    check_sendertype: player|console
Check if the initiator is of the given type. Some PlaceholderAPI placeholders rely that the initiator is a player, and throw a Java-exception if the player is null. To avoid this, you must use check_sender as a boundary check if you are using player-related placeholders. check_sendertype is evaluated before all other checks.

## check_operator
    check_operator: yes|true|<Numeric >= 1.0>

Tests if the sender is a server operator. This is tested on both: standard minecraft OP and LuckPerms auto-op ("luckperms.autoop").

## check_list
    check_list: <List of player-names>
Tests if the initiator is included in the given list of player-names. The player-names must be separated by ", ".

# Operators
## Inverse: "!"
This operator inverts the content of the rule.

    check_permission: "!ragnarök.acolyte"

In this example, the check is successfull if the player does NOT have the "ragnarök.acolyte" permission.

# Hints
1. If the config parser has problems with "!", you can enclose the complete value-string in quotation marks "".
2. If you use operators together with a list, the whole list is affected. You cannot invert individual list-elements.
3. You can't have more checks of the same type in the same action. Please use two actions instead.
4. Checks are evaluated as "AND", this means the initiator must fulfill all checks. There is no "OR", if you need this you must write your own custom check rule and register it using the SequencerAPI.
5. If the checks throw an Exception, the complete sequence is stopped. This is security by design to avoid a sequence running any lateron privileged action without a propper access-check before.