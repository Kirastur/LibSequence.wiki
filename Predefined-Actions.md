The plugins using LibSequence are able to define their own actions. LibSequence comes together with a set of out-of-the box actions:

### broadcast
Sends a broadcast to all players.

    message: <Message-Text sent as broadcast to all players>
    permission: <Minecraft-permission, e.g. ragnarök.notify>

The **message** attribute is mandantory. Here you define the message which should be broadcasted to the players. Placeholders are resolved automatically. You can use the "§" char to select a color.

Normally the broadcast is sent to all palyers. But you can limit the broadcast by defining the optional **permission** attribute. Then the boadcast is only sent to players having this permission.

Attention: _Broadcast_ is a standard minecraft-feature, so _localized messages_ and _includes_ are not working here. Please use the _notify_-action is you need more control over the message you would send.



### check
This action checks if the sender fulfills the given **rules**. If not, the sequence stops at this point. You can set one ore more check-rules. If more than one rule is set, the player must fulfill **all** of them.

    check_<RuleName>: <value to check>
    denymessage: <Message sent to the player if check fails>

There are different checks-rules avail:

* check_condition: Checks if value is "yes" or "true", or if numeric >= 1.0
* check_sendertype: "player" or "console". Check if initiator (after chain resolving) is of this type. 
* check_operator: If set to "yes" the sender/initiator must be OP
* check_permission: The sender/initiator must have the given permission
* check_region: The sender/initiator must stay inside the given WorldGuard region
* check_list: The player sender/initiator must be included in the given player-name enummeration. Multiple player-names are sperated by ", "

The "check" action is also is very usefull in conjunction with PlaceholderAPI "Math" and "CheckIitem" placeholders.

You can use "-" as operator to invert a rule. Please see [[Checks]] for more informations about the possible check-rules and their options.


### command
Executes a given minecraft command.

    command: <Minecraft command which sould be executed without leading "/" >
    sender: console|initiator

The command itself must be set in the **command**-attribute. You can disable the "command" action in the config.

Normally the command is executed as server console. But you can select that the command should be executed in the context of the initiator (the player who triggered the sequence start). For this, set the optional attribute **sender** to "intiator". Other value for **sender** is "console" (which is the same as you obmit the "sender"-attribute).
Chained interactions (e.g. Player => Button => CommandBlock => Sequence) are resolved automatically to get the "real" initiator.

### info
Sends a info-message to the server-console (like _plugin.getLogger().info_)

    message: <Message-Text sent to console>
    level: info|warning

The text given as **message** is sent to the server-console. On most servers you cannot use text-colors here. 

The **level** is optional and defines if the text should be sent as "INFO" or "WARN". If obmitted, "INFO" is used.

### notify
Sends a message to all players or to a limited group of players.

    message: <Message-Text sent to the players>
    include_permission: <Minecraft permission, e.g. "ragnarök.acolyte">

If permission is obmitted, the message is send to all players. If a permission is given, the message is only sent to players which have the permission.

### title
Sends a title to all players or to a limited group of players.

    title: <The 1st line of Title-Text>
    subtitle: <The 2nd line of Title-Text>
    include_permission: <Minecraft permission>
    fadein: <Duration of the Fade-In in ticks, defaut is 10 (0,5 seconds)>
    stay: <Duration of the Stay in ticks, defaut is 70 (3,5 seconds)>
    fadeout: <Duration of the Fade-Out in ticks, defaut is 20 (1 second)>

If permission is obmitted, the title is displayed to all players. If a permission is given, the message is only sent to players which have the permission. fadein, stay and fadeout are optional. At least title or subtitle must be set.


    