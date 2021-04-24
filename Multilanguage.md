You can define a message in more than one language. When the message should be sent to a player, the LibSequence query the language (locale) of the player and tries to load a language-specific message. For this, simply add the locale-code at the end of the original attribute, separated by a "_".

    message: "text in english"
    message_de: "Text in deutsch"
    message_de_de: "Text in deutsch für Deutschland"

The system first tries to resolve the complete 5-digit localce string ("de_de"). If no atribute is found, the right three chars are cut off and an attribute with the shorten name ("de") is searched. If also not found, the normal attribute is taken.

The Attribute "message" is only an example here. It is the job of the specific action to define, which attributes are resolved by the multilanguage-feature.