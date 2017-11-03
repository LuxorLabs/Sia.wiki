# Luxor Labs Explorer Refactor

The Sia Explorer operates by scanning the Consensus set.  

While scanning the consensus set, the Explorer module builds up "block facts" for each block.  The block facts are stored in BoltDB and maintained as the consensus is scanned.  

The block facts contain cumulative stats about the state of the blockchain; e.g. total contracts, hashrate, storageproof counts, etc...

The block itself is retrieved from the consensus, along with it's transactions.  The block facts are returned as part of the payload in the API


# Additions
The routes that exist today will not change.  

`/explorer` will return the current block, which is defined as the last block added to consensus

`/explorer/pending` will return the pending block, which is defined as the block currently being mined.  It contains a real-time list of transactions that have been broadcast.

To subscribe to the websockets: 

`/explorer/ws` Subscribes to the consensus websocket.  The explorer will push data to this websocket whenever a consensus update occurs

`/explorer/tx/ws` Subscribes to the transaction websocket.  The explorer will push data to this websocket whenever transactions are broadcast and added to the mempool

We will add additional parameters to the blocks route.  These are mutually exclusive with "height"
`/explorer/blocks?from=${from}&to=${to}` - This will allow clients to get a list of blocks from the explorer

