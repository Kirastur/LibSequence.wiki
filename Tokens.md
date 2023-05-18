Tokens are the libsequences way to authorize some operations. There are 5 differend kinds of Tokens, all are using the _LibSequenceToken_ object

## ownerToken
This token is used to prove ownership of a section (a set of sequences). You need this e.g. if you want to reload or remove sequences, or perform some other admin-functions with them. Note: Each section must have its own ownerToken, you can't reuse an ownerToken for more than one sections.

## securityToken
This token is needed to start a sequence. You as the owner of a sequence can acquire a securityToken for the sequences you own. Then you can handover this Token to a 3rd party plugin. This plugin can now use the securityToken to start the sequence. You don't need a security token if the sequence is published in a directory. 

## authorizationToken
If you extend libsequence by adding a custom action, you can protect your action for execution. For this you lock the action with an authorizationToken. When someone else starts a sequence, he had to add a list of authorizationTokens to his runOptions. The libsequence checks if he delivered the authorizationTokens for all action used in the sequence he is calling.

## runnerToken
When you start a sequence, you provide a runnerToken to proof you as the owner of this running instance of the sequence. This runnerToken is needed e.g. if you want to cancel this sequence.

## apiToken
This Token is needed if you want to manage the LibSequence API itself, e.g. to disable the API when the server shuts down.



