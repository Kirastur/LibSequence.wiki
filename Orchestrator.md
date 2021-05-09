The Orchestrator is a "Manager of Managers". He is responsible to start the different Managers (subsystems) in the correct order an initialize them by registering the out-of-the-box actions, placeholder-resover, chain-resolver etc.

The SequencerAPI is just a simple wrapper around the Orchestrator to have a centralized point for presenting selectecd funtions from all managers to the upper application.

Except for private Sequencers there is no need to access the Orchestrator directly. Pleas see the dedicated chapter about [[Private Sequencers]].