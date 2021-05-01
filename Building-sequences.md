# Step
A step is an unordered collection of name/value-pairs, called **attributes**. 

## Examples

    action: broadcast
    message: Hello
    wait-after-action: 5

The action here is „broadcast“. An _action_ defines what should happens in ths step. "broadcast" is one of the build-in actions, it simply sends a message to all players using the standard minecraft broadcast function.

This action needs additional information: The text which should be broadcasted to the players.
So this action requires an additional attribute containing the message which should be sent.
This additional attribute has a fixed name „message“. Other actions can use other attribte names. The attributes needed for an action are described in the documentation for this specific action.

After the message is sent via brodacst, the sequence wait 5 seconds before going to the next step.

The order of the attributes in the step is not relevant. But it's a good design to place the „action“ attribute on top, the „wait-after-action“ attribute on the botton and the action-specific attributes between them.

## Predefined Attribute Names
The valid and required attributes are definded by the action. Some attributes are predifined by LibSequence itself.

### action
This name defines the action which should be executed when the sequence reaches this step.

### wait-after-action
This name defines how long the sequence should pauses after the action is executed. Time is given in seconds.

### check_*
Multiple check definitions used by "check" actions.

### include_*
Multiple rules which players should be included in message-sending, e.g. in "notify" and "title".

# Sequence of steps

The steps mentioned above are now connected to a sequence using an incrementing number. The steps are executed in the given order. If a step-number is missing, the sequence stopps at this point. Every sequence starts at step 1.

    1:
        action: broadcast
        message: First notification
        wait-after-action: 10

    2:
        action: broadcast
        message: Second notification 10 Seconds later

In ths example we have two steps: The first "message" is brodcasted just after the sequence has started. The second broadcast is executed 10 seconds later.

# Multiple Sequences ("section")

Every sequence have a name. So you can handle more than one sequence. If you use the local sheduler, the sequences have to be defined in the LibSequence config.yml. You must place the sequences in the predefined section „sequences“ there.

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
