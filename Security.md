## Sequence-Scope
Per default a sequence is private. To start s sequence, one of the following conditions must be fulfilled:
* You own the sequence (you have the corresponding _callback_-object)
* You as the owner handover a _secutity token_ to the plugin who wants to run the sequence
* You publish the sequence in the directory

## Callback-Object
The callback-object is used as an interface between libsequence and your plugin. You need the callback-object for the following roles:
* You want to run a sequence
* You own sequences which you want to run, or want to pulish them to other plugins
* You extend the libsequence by custom actions or other custom extensions

The callback-object is supposed to be a "secure" object, which means no other plugin should know about your "callback"-object. There is no API-Function or interface (template) for custom extensions to query a foreign "callback"-object. Some libsequence-functions require to present them the callback as authorization.

