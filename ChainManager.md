The ChainManager treats the resolvement of chained interactions. For this it manages a list of resolvers. Together with LibSequence there is one resolver included which handles sequences started by a CommandBlock,

You can add additional resolvers by using the following API-Command:

### registerChain
    public void registerChain(LibSequenceChain chain)
This function registers a new chain resolver. 

This Manager has no errorCodes an no individial Exception.

Defining new resolvers is not covered by this documentation. Please see the source-code at Github.