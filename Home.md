![Seecoin Banner](https://raw.githubusercontent.com/wiki/seercoin/seercoinconsensus/images/seercoinBanner512.png)

# Seercoin Consensus Library

Seercoin is a crytocurrency with local validation of transactions and blocks.  Each block can be validated as a standalone object and a chain of valid blocks is a valid blockchain.  Likewise, each transaction when combined with the required witness data can be validated.  This allows validation of blocks in a distributed fashion.

## Software Organization Philosophy 

This library defines the rules for validating blocks.  It does not contain any other functionality.  Seercoin clients are responsible for actually creating blocks that meet these rules.

This separation of functionality allows the consensus code to be kept as simple as possible.  

The library's API uses "C" to allow it to be used by clients from a wide range of other languages.