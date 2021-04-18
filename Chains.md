Chained Interaction are resolved automatically at sequence-start. This is done on-the-fly in the background.

Currently the follwing chains are detected:
* Player => Button => CommandBlock => Sequence
* Player => Pressure Plate => CommandBlock => Sequence

For this, the Chain Resolver listens to _PlayerInteraction Events_ and collect them into a buffer. You can disable the listener in the configuration file.

The out-of-the-box chain resolver does not detect Tripwire or Redstone. But you can extend the LibSequence with your own custom chain resolver. Please see the sourcecode on _Github_ for more information.


