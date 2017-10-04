# Setting up and operating `geth`

## Build `geth`

**References**

  * go-ethereum wiki <https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum>

> Using ubuntu 16 and 17

**Prerequisites**

* go 1.8
* python 3.6
* cmake 3.5.2
* build-essentials 

**Step by step**

1. Build go-ethereum: <https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum>
2. Test  
    ```
    ./build/bin/geth version
    ```

## Set up a `geth` node in a private network

**References**

* Docs: <https://ethereum.gitbooks.io/frontier-guide/content/cluster.html>
* Github ethereum wiki: <https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster>

1. Background

  * Ethereum nodes connect to a _network_.
  * A _network_ is designated by a _number_.
      * The main Ethereum network is number `1`
      * There are several test networks ran by the community
  * A new _network_ is created by specifying its _genesis_ parameters
      * A new _network_ has to have at least one _account_ (the base account)
  * When running your private network you need to make sure your nodes don't try to participate in a global network

2. Preparation

  Create and record this information in a `README` file

  * Pick a network number (use a convention in case you need to make more networks in the future)
      * `3030101` (for example '3030' is my prefix, '1' means 'dev', and '01' is the first dev network)
  * Pick a convention for node names
      * `acme-dev-01-01` (for example 'acme' is my project, in network 'dev-01', this is node '01')
  * Create a working directory for the first node (geth calls it `datadir`)  
      * `/data/var/acme-dev-01-01`

3. Create base account

  `./build/bin/geth --datadir="/data/var/acme-dev-01-01" account new`

  Record in the `README` file:
    * base account: 0xef2f0dc82050c5a3dd46a5b024a5f38d01555892

  This creates a key under `datadir`/keystore.  The key is a JSON file (by convention the name
  includes a UTC timestamp string and the account ID of 20 bytes in hex)
  
4. Create _genesis_ file

  Reference: https://ethereum.stackexchange.com/questions/2376/what-does-each-genesis-json-parameter-mean
  
  The 'alloc' account is the addreess of the account created at step 1.
  
  ```
  {
  "config": {
    "chainId": 3030101,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },

  "difficulty": "0x20",
  "gasLimit": "0x20000000",

  "timestamp": "0x00",
  "extraData": "0x",

  "alloc": {
    "ef2f0dc82050c5a3dd46a5b024a5f38d01555892": { "balance": "1000000" }
  }
  }
  ```

5. Initialize the network - run geth 'init' using the 'genesis' file.

  ```
  ./build/bin/geth --datadir="/data/var/acme-dev-01-01" --verbosity 6
    init ./genesis.json
  ```
  This creates `datadir` chaindata and lightchaindata (databases)
  It prints the hash of the genesis block - for example hash=176123…41b801

6. Run the node in _console_ mode

  ```
  /data/bin/geth \
	--datadir="/data/var/acme-dev-01-01" \
	--networkid=3030101 \
	--identity="acme-dev-01-01" \
	--verbosity 6 --nousb --ipcdisable  --nodiscover --maxpeers=4 \
	console 2>> /data/var/acme-dev-01-01/geth.log
  ```

  Notes:
  
    * The network ID is the same as the chainID in the genesis file
    * You can tail the log to trace its operation:

    ``` tail -f /data/var/acme-dev-01-01/geth.log ```

7. Run mining, build the DAG

  `> miner.start(1)`

  Watch the log for these entries to learn when the DAG is complete:

  > INFO [09-14|01:35:33] Generating DAG in progress  epoch=1 percentage=99 elapsed=4h32m4.737s
  
  `> miner.stop()`

8. Verify the base account

  ```js
  > eth.coinbase  
  "0xef2f0dc82050c5a3dd46a5b024a5f38d01555892"  
  > eth.accounts  
  ["0xef2f0dc82050c5a3dd46a5b024a5f38d01555892"]  
  > eth.getBalance(eth.coinbase)  
  1000000  
  ```

## Operate the `geth` node

### Create new accounts

  Each account needs a password (we will use "test" for all accounts)

  ```js
  > personal.newAccount("test")
  "0x0ae9747a881f86d4fbf5901961370f6c57246c02"  
  > eth.accounts
  ["0xef2f0dc82050c5a3dd46a5b024a5f38d01555892", "0x9394b9a603cc67e8c3e6ef88d151b73c3b829d9a"]
  ```

  Refer to an account by either the hex string staring with "0x":
  > "0x9394b9a603cc67e8c3e6ef88d151b73c3b829d9a"

  or the eth.accounts element:  

  > eth.accounts[1]

  Before using an account as a _source_, the account must be _unlocked_

  ```js
  > personal.unlockAccount(eth.accounts[0], "test")
  > personal.unlockAccount(eth.accounts[1], "test")
  ```  

  Check the balance (in _wei_ and _ether_)

  ```js
  > eth.getBalance(eth.accounts[1])
  > web3.fromWei(eth.getBalance(eth.accounts[1]), "ether")
  ```

### Basic transactions - send ether to the new account

  First unlock the _source_ account:

  ```js
  > personal.unlockAccount(eth.accounts[0], "test")
  ```

  Then execute the transaction:

  ```js
  > eth.sendTransaction(
      {from: eth.accounts[0],
       to: eht.accounts[1],
       value: web3.toWei(1, "ether")})
  "0x88f0e3555d669eab1bc23b6bdd60cd191d1675666a33b71210da89a5ebbd8159"
  ```

  This prints the transaction hash (the ID of the transaction).
  
  The transaction must be _mined_ in order to be _executed_ in the chain:
  
  ```js
  miner.start(1); admin.sleepBlocks(1); miner.stop()
  ```
  
  Check the transaction:

  ```js
  eth.getTransaction("0x88f0e3555d669eab1bc23b6bdd60cd191d1675666a33b71210da89a5ebbd8159")
  {
  blockHash: "0x8aeba6580c830d39159d7824b9964685e7e501b2f72aef9074a30f3648e6178a",
  blockNumber: 434,
  from: "0xef2f0dc82050c5a3dd46a5b024a5f38d01555892",
  gas: 90000,
  gasPrice: 18000000000,
  hash: "0x88f0e3555d669eab1bc23b6bdd60cd191d1675666a33b71210da89a5ebbd8159",
  input: "0x",
  nonce: 0,
  r: "0x863e70aabdb7a5fb0b33f1ecfaf459bd4490f61348b8033e5ea420a4af480cf2",
  s: "0x4a0f544e7cee4d2bf46fc31fed2308ca39f3092eac35882d0cd6805a40678ac9",
  to: "0x9394b9a603cc67e8c3e6ef88d151b73c3b829d9a",
  transactionIndex: 0,
  v: "0x3c4e",
  value: 1000000000000000000
  }
  ```

  Notes:
    * blockHash would be NULL if the transaction was still pending (i.e. not yet _mined_)
    * blockHash indicates the block in the chain that executed this transaction
    * value is in _wei_ (not _ether_)


### Mine and inspect transactions and chain blocks

  Retrieve the genesis block:

  ```js
  > eth.getBlock(0)
  ```

  Retrieve the last block:
  
  ```js
  > eth.blockNumber
  > eth.getBlock(eth.blockNumber)
  > eth.getBlock("latest")
  ```

  Retrieve _transactions_ and _transaction receipts_ (assume latest block has at least one transaction):

  ```js
  > eth.getBlock("latest").transactions
  ["0x5adbe3261e8c3d8bbe4e0eee97df4f0021d8e08987749d5b45692eb333450db5"]
  > eth.getBlock("latest").transactions[0]
  "0x5adbe3261e8c3d8bbe4e0eee97df4f0021d8e08987749d5b45692eb333450db5"
  > eth.getTransaction(eth.getBlock("latest").transactions[0])
  > eth.getTransactionReceipt(eth.getBlock("latest").transactions[0])
  ```

  Mine when you need to.  The miner is designed to mine empty blocks all the time so you don't want to let the miner run continuously in the background.
  
  ```js
  > miner.start(1)
  > eth.mining
  > miner.stop()
  > eth.mining
  > miner.start(1); admin.sleepBlocks(1); miner.stop()
  ```

  Gas is the unit used to express the fees for mining, executing contracts and storing state.

  ```js
  > eth.gasPrice
  > miner.setGasPrice()
  ```

### Pending transactions and queues

  The node keeps a queue of all transactions submitted to it.  It picks up transactions from the queue, in order (based on the sequence number called _nonce_) and broadcasts them to the network.  Once transactions are broadcast to the network they are _pending_.  Once transactions are included into a block that gets mined and appended to the chain, they are completed (no longer _pending_ or _queued_ by this node).
  
  See pending transactions:

  ```js
  > eth.pendingTransactions
  ```
  
  See the local node's transaction queue:
  ```js
  > txpool.status
  > txpool.inspect
  ```
  
  Transactions can fail for several reasons - for example the gas limit specified was insufficient, funds were insufficient, contract execution had an exception.  A transaction can be modified by keeping the same _nonce_ (the sequence number), modifying the failed parameters and increasing the gas limit compared to the prior version of the transaction (this is a rule that miners apply - if the gas of a new transaction with the same _nonce_ is higher, take it and ignore the previous one).


## Add more `geth` nodes to the private network

For the purpose of creating a private dev network we are taking the following approach:

* We disable the gossipping p2p protocol that geth uses to find other nodes on the network (by using ```geth``` option --nodiscover).  Instead, we add peers manually.
* We are not using boot nodes (see `geth` option _--bootnode_) but instead manually _init_ each new node and add it to the network manually.

1. On the existing (first) node, run:

    ```js
    admin.nodeInfo
    ```
Note the _enode_ field - it is the URL that other nodes can use to reach this node:

```js
 enode: "enode://883bc715a0bc4387b0a2cae9b8adbf41634d774aee4668f0ad0327de55a64f0f7f26f4f4d807e023b855eac047580ac3641641e738d05283e76f5e6d3f51ca2a@[::]:30303?discport=0",
```

However the local IP address is not available in the URL - instead it shows the IPv6 localhost "[::]".

Replace the IPv6 address with the IP address that you want the other nodes to connect to this first node, for example:

> "enode://883bc715a0bc4387b0a2cae9b8adbf41634d774aee4668f0ad0327de55a64f0f7f26f4f4d807e023b855eac047580ac3641641e738d05283e76f5e6d3f51ca2a@10.10.10.1:30303?discport=0",


2. On the second node - init with the same genesis file as the original node (it is essential to use the same genesis.json file because the block 0 hash is dependent on it and the node will not join a network with a different block 0 hash)

  * Choose a name for this node - in my example `acme-dev-01-02` (second node in dev network 01).
  * Create a corresponding _datadir_ /data/var/acme-dev-01-02

    ```
    ./build/bin/geth --datadir="/data/var/acme-dev-01-02" --verbosity 6
      init ./genesis.json
    ```

3. Start the second node

Use the same network ID as the first node.


    ```bash
    ./build/bin/geth \
      --datadir="/data/var/acme-dev-01-02" \
      --networkid=3030101 \
      --identity="acme-dev-01-02" \
      --verbosity 6 --nousb --ipcdisable  --nodiscover --maxpeers=4 \
      console 2>> /data/var/acme-dev-01-02/geth.log
    ```

4. Verify

  On both nodes, run the following to make sure both nodes see each other:

  ```js
  admin.peers
  net.peerCount
  ```

  Once the nodes sync up, also check:

  ```js
  eth.blockNumber
  eth.getBlock("latest")
  ```
