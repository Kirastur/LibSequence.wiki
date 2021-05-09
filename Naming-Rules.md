To get a better understanding of the functions, we use the following naming conventions:

* _isSometing_ is a simply getter for a boolean value
* _getSomething()_ is a simply getter for a non-boolean value if used without(!) any parameters. In this case no Exceptions are used
* _hasSomething_ searches a list for a given value and returns _true_ if found, otherwise _false_. Normally no Exceptions are used
* _getSomething(parameters)_ Searches for a specific value e.g. in a list. If the value is not found, an Exception is thrown
* _findSomething(parameters)_ Searches for a specific value e.g. in a list. If the value is not found, a _null_ value is returned.
* _validateSomething()_ Perform some validations. On success, the function returns, on fail an Exception is thrown

We have some functionallity where it is important if a string does not exists of if it is an empty string. So inside LibSequence a null-String is a valid and meanful value. If you call a LibSequence function where null or empty does not matter, you can use both options equally.