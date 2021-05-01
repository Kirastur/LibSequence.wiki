# Conditions
Conditions are used if a boolean decision is needed ("yes" or "no"), e.g. as part of an `include_*` or `check_*` rule.

## Literal string
A condition is true if the condition-text is one of the words "yes" or "true". A condition is false if the condition-text is one of the words "no" or "false".

## Numeric (float point)
A condition is true, if the condition-text can be converted to a numeric value (of type "double"), and the resulting value is equal or greater than 1. The condition is false if the resulting value is lower than 1.

## Generic
If none of the tests above delivers a clearly result, a false is returned which means the condition fails.


