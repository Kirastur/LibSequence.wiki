The plugins are able to define their own actions. The folling action are out-of-the box available in LibSequence:

### broadcast
Sends a broadcast to all players.

    message: <Message-Text sent as broadcast to all players>

Placeholders are resolved automatically. You can use the "§" char to select a color.

### check
Check if the sender fullfill the given conditions. If not, the sequence stops at this point. You can set one ore more check-criteria. If more than one ist set, the player must fullfill all of them.

    check_condition: yes|true|<numeric value greater or equal 1.0>
    check_region: <WorldGuard Region Name>    (The sender must stay inside the given region)
    check_permission: <permission>            (The sender must have the given permission e.g. "ragnarök.acolyte")
    denymessage: <Text>                       (Message sent to the sender if the check fails and therefor the sequence stops)

The "check_condition" is very usefull in conjunction with PlaceholderAPI "Math" and "CheckIitem" placeholders.


### command
Executes a given minecraft command.

    command: <Minecraft command which sould be executed without leading "/" >
    sender: console|initiator

The command itself must be set in the "command"-attribute. You can disable the "command" action in the config.

Normally the command is executed as server console. But you can select that the command should be executed in the context of the initiator (the player who triggered the sequence start). For this, set the optional attribute "sender" to "intiator". Other value for the "sender"-attribute is "console" (which is the same as you are obmitting the "sender"-attribute).
Chained interactions (e.g. Player => Button => CommandBlock => Sequence) are resolved automatically to get the "real" initiator.

### info
Sends a info-message to the server.console (like _plugin.getLogger().info_)

    message: <Message-Text sent as info to console>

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


    