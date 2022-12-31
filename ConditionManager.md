# Overview
Conditions are used if a boolean decision is needed ("yes" or "no"), e.g. as part of an include_* or check_* rule. Conditions in general are described in the chapter [[Conditions]].

# Using conditions in custom actions
You need conditions if you want do develop an action which has a special attribute, and this attribute is wokrking as a switch to enable or disable a specific feature of the action.

So you need a way to parse a String (attribute value) to a boolean. You can simply ask the _runningSequence_ to do it for you.

    public boolean resolveCondition(String conditionText)

# Developing your own condition-rules
The conditions are hard coded in LibSequence. You cannot modify the behaviour of the Conditions.

This Manager has no errorCodes an no individial Exception.