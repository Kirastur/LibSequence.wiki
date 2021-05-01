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

# Operators
## Inverse: "!"
This operator inverts the content of the rule.

    check_permission: "!ragnarök.acolyte"

In this example, the check is successfull if the player does NOT have the "ragnarök.acolyte" permission.