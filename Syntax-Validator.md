A syntax check is done on load and before every sequence execution. A sequence having a syntax error cannot be started.

The syntax validator checks the following requirements:

* The action for each step is known 
* Required attributes are all present
* Only attributes known by the specific action are used in each step.
* Steps are in continuous order (1, 2, 3...) with no missing number between
* All individual validations defined by each action are passed

**Important:** The plugin config loader cannot detect duplicate entries, so the LibSequence Syntax Validator cannot warn about it.