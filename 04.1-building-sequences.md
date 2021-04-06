# General
A sequence is a collection if steps.
A step is a unordered list of name/value pairs, called attributes.
Some names have a special meaning. Other names are used only in specific scenarios

# Predefined Names

### action
This name defines the action which should be executed when the sequence reaces this step.

### wait-after-action
This name defines how long the sequence should pauses after the action is executed. Time is given in seconds.

# Examples

### Single Step
Let's have an example:

    action: broadcast
    message: Hello
    wait-after-action: 5

The action here is „broadcast“. This is one of the build-in actions. It simply sends a message to all players.

This action needs additional information: The text which should be broadcasted to the palyers.
So this action needs a additional attribute containing the message which should be sent.
This additional attribute has a fixed name „message“. Other action can have other attribte names. The attributes needed for an action is described in the documentation for this specific action.

After the message is sent via brodacst, the sequencese wait 5 seconds before going to the next step.

The order of the attributes in the step are not relevant. But is a good design to place the „action“ attribute on top, the „wait-after-actio“ attribute on the botton and the action-specific attributes between them.

# Sequence of steps

The steps mentioned above a now connected to a sequence using an incrementing number. The steps are executed in the given order. If a step-number is missing, the sequence stopps at this point. Every sequence starts at step 1.

    1:
        action: broadcast
        message: First notification
        wait-after-action: 10

    2:
        action: broadcast
        message: Second notification 10 Seconds later

In ths example we have two steps: The first "message" is brodcasted just after the sequence has started. The second broadcast is executed 10 seconds later.

### Multiple Sequences

Every sequence have a name. So you can handle more than one sequence. If you use the local shedduler, the sequences have to be defined in the LibSequence config.yml. You must place the sequences in the predefined section „sequences“ there.

    sequences:

        demo:
            1:
                action: broadcast
                message: this is a demo broadcast

        sunrise:
            1:
                action: command
                command: time set day
                sender: initiator 

# Syntax check
The syntax of a sequence is checked when the sequence is loaded or reloaded into plugin memory. Sequences with contains errors are not listed in outputs and cannot be executed.

_If you are using 3rd party actions you must take care that the action is registered before you can load your sequence._

# Buildin Actions
There are two actions already build in. We expect that you write your own actions to extend the LibSequence functionallity.

### broadcast
Sends a broadcast to all players. The message-text must be set in the "message"-attribute.

### command
Executes a given command as it was entered in the server console. The command itself must be set in the "command"-attribute. You can disable the "command" action in the config.

Normally the command is executed as server console. But you can select that the command should be executed in the context of the initiator (the player or command block who triggered the sequence start). For this, set the optional attribute "sender" to "intiator". Other value for the "sender"-attribute is "console" (which is the same as you are obmitting the "sender"-attribute).