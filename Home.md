Luxor Labs Explorer Refactor

The Sia Explorer operates by scanning the Consensus set.  

While scanning the consensus set, the Explorer module builds up "block facts" for each block.  The block facts are stored in BoltDB and maintained as the consensus is scanned.  

The block facts contain cumulative stats about the state of the blockchain; e.g. total contracts, hashrate, storageproof counts, etc...

The block itself is retrieved from the consensus, along with it's transactions.  The block facts are returned as part of the payload in the API