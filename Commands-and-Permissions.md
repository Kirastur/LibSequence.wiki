# Commands
All commands can be executed by using the „/libsequence“ command.

### /libsequence start _SequenceName_
Starts the Sequence with the given name. The sequence must be defined in the LibSequence's config.yml.

### /libsequence stop _SequenceName_
Stops all sequences with the given name which are currently running. Does only work for sequences defined in the LibSequence's config.yml.

### /libsequence list
List all sequences defined in the LibSequence's config.yml.
Only sequences the caller has execute-permission for are listed.

### /libsequence info
List all curently runnung sequences. Only sequences defined in in the LibSequence's config.yml are print out.

### /libsequence reload
Reload all sequences from the LibSequence's config.yml. 
Does not affeced sequences loaded by the SequencerAPI. 

# Permissions
There are two types of permission: Command-based and sequence-based.

Command-based permissions are needed to execute a specific command. Per default only OP is allowed to execute /libsequence commands

`libsequence.command.start`: Can execute /libsequence start <SequenceName>

`libsequence.command.cancel`: Can execute /libsequence cancel <SequenceName>

`libsequence.command.list`: Can execute /libsequence list

`libsequence.command.info`: Can execute /libsequence info

`libsequence.command.reload`: Can execute /libsequence reload

`libsequence.command.*`: Can execute all commands

To have access to a specific sequence (e.g. start or cancel a sequence) the palyer does also need a permission dedicated to this sequence. The name of the permission is derived from the sequence name „libsequence.sequence._SequenceName_“. E.g. if you have a sequence called „demo“, the permissionname is „libsequence.sequence.demo“.

Or you can use `libsequence.sequence.*` to grant the player access to all sequences.


The permission system does only check if the start or cancel is called by the /libsequence command. Is does not care if the sequence is started or cancelled by the ControlAPI.