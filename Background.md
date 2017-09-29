# Background `geth`

The `geth` node is a single binary.  It can run in *console* mode - it runs a JavaScript interactive console, which we will use.

The main functions of the `geth' node:

  * exposes its functions over a JSON RPC interface (TCP/8545)
    * <https://github.com/ethereum/wiki/wiki/JSON-RPC>
  * participates in the Ethereum network protocol (TCP/30303)
    * <https://github.com/ethereum/wiki/wiki/Ethereum-Wire-Protocol> 
  * runs an interactive JavaScript console and exposes a JavaScript API which mirrors the JSON RPC API and adds convenience and administrative functions
    * <https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console>
  * stores the Ethereum state (fully or partially)
    *  see 'state and data structures' below
  * mines - i.e. collects Ethereum transactions into blocks and appends them to the chain based on the [consensus protocol du jour](https://github.com/ethereum/wiki/wiki/White-Paper>)
   

## State and data structures

**Chain**

  * a list of _blocks_
  * stores both _state_ and _transactions_ (as well as _transaction receipts_)
  * the _block_ contains:
    * parent hash, beneficiary (miner)
    * state root
    * transaction root
    * receipts root
    * logs bloom filter

**State**

  * the state of the entire chain is a list of accounts
  * the 'state' is stored in a 'state database' (and the chain stores the root hashses of the storage trees)

**Accounts** - all 'state' is stored in accounts

  * 20 byte address
  * can be 'person' or 'contract'
  * contains:
    * the nonce (a sequence number for transactions)
    * balance of 'ether'
    * code (if contract)
    * storage (a key/value system with both keys and values being 32 bytes)

**Messages & Transactions**

  * a _transaction_ is triggered by a 'person' account; contains: 
    * sender (sig), receipient, amount (ether)
    * data (optional - contract code or arguments)
    * gas info (limit in gas units and gas price offer)
  * a _message_ is triggered by a contract and is internal to a node execution env - contract calling another contract; contains:
    * sender (implicit), receipient, amount (ether)
    * data (optional)
    * gas info (limit in gas units)
 * a _transaction receipt_ contains:
    * state post transaction  |  gas used  |  loogs  |  bloom filter for logs
    * a _log entry_ contains:
      * logger address | list of topics (32B each) | data

**Contract code**

  * can access the incoming message (sender, amount, data) and block header data
  * storage:
    * stack (LIFO)
    * memory - a byte array infinitely expandable
    * long-term storage - a key/value store (32B keys, 32B values)
  * return: a byte array of data

**To be covered in the future**

  * events, logs and returned data
