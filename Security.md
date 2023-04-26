## Sequence-Scope
Per default a sequence is private. To start s sequence, one of the following conditions must be fulfilled:
* You own the sequence (you have the corresponding _callback_-object)
* You as the owner handover a _secutity token_ to the plugin who wants to run the sequence
* You publish the sequence in the directory

## Callback-Object
The callback-object is used as an interface between libsequence and your plugin. You need the callback-object for the following roles:
* You want to run a sequence
* You own sequences which you want to run, or want to publish them to other plugins
* You extend the libsequence by custom actions or other custom extensions

The callback-object is supposed to be a "secure" object, which means no other plugin should know about your "callback"-object. There is no API-Function or interface (template) for custom extensions to query a foreign "callback"-object. Some libsequence-functions require to present them the callback as authorization.

## Authorization key
If you extend libsequence by adding a custom action, you can protect your action for execution. For this you lock the action with an "authorization key". When someone else  starts a sequence, he had to add a list of authorization keys. The libsequence checks if he delivered the authorization key for all action used in the sequence he is calling.
