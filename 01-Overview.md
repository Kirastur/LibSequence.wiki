Lib Sequence is designed to run a sequence of actions with predefined waits between each step.

Each Step contains:
* An Action which shoud be performed
* Optional data needed by the action
* An optional wait before jumpover to the next step

An Action can be
* A predefined action delivered together with LibSequence
* A Mincecraft command
* A custom action provied by 3rd party plugins using the LibSequence API

A Sequence is an ordered list of steps. The steps are executed straight forward one by one in the defined order. Branches, loops, conditions etc. are not implemented. The sequence stops after the last step is executed.
