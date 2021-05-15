# General
A **sequence** is an ordered collection of steps.

A **step** is an unordered list of name/value pairs, called **attributes**.

Sequences are grouped together to **sections**. Normally a section represents a single plugin using the LibSequence.

The action which is taken when a step is reached is called **action**.

Some actions use customizable filter, called **rules**, e.g. _check_ or _include_.

A **condition** is a way to cast a string into a boolean to detect if a calculated value should be handled as a positive result.

Sequences can be published in a **Directory** so other plugins can use them.

# Example
    sequences:
    
       demo:
          1:
             action: notify
             message: Sequence is started by %PLAYER%
             message_de_de: Spieler %PLAYER% hat die Sequence gestartet
             include_operator: yes
             include_console: yes
          2:
             action: broadcast
             message: First notification
             wait-after-action: 10
          3:
             action: broadcast
             message: Second notification 10 Seconds later
