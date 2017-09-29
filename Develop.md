# Developing apps - `geth` and `solidity`

## Basics

Ethereum programs are called _smart contracts_.  They compile into the Ethereum Virtual Machine (EVM) byte code and they are burned into the blockchain.  They can use memory and stack for operation and account storage as well as the chain itself as persistent storage.  They are accessed by executing _transactions_ with the chain.  _Transactions_ must be initiated by an account owner.  Once a _transaction_ is initiated and the contract code runs, contracts (i.e. programs) can interact with each other using _messages_.

There are various programming languages that compile into the EVM byte code.  We will use [```solidity```](https://github.com/ethereum/solidity).

## Solidity - compile, deploy and run

Install solc - <http://solidity.readthedocs.io/en/develop/installing-solidity.html>

### Step by step sample

1. Compile [`test_store_mini.sol`](../../ethereum-guide/blob/master/samples/test_store_mini.sol)

  ```
  solc --abi --bin test_store_mini.sol
  
  ======= test_store_mini.sol:TestStoreMini =======
  Binary:
6060604052341561000f57600080fd5b60cb8061001d6000396000f30060606040526000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b11460465780636d4ce63c14606657600080fd5b3415605057600080fd5b60646004808035906020019091905050608c565b005b3415607057600080fd5b60766096565b6040518082815260200191505060405180910390f35b8060008190555050565b600080549050905600a165627a7a723058207f8df8712b0f800d4c4d86619816cad0db9ab064aa3fb9f6462be97920cc95de0029
  Contract JSON ABI
  [{"constant":false,"inputs":[{"name":"x","type":"uint256"}],"name":"set","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"get","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"}]
```

2. In `geth` console - load the contract

  ```js
  > test_store_mini_abi = [{"constant":false,"inputs":[{"name":"x","type":"uint256"}],"name":"set","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"get","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"}]
  
  > test_store_mini_bin = "0x6060604052341561000f57600080fd5b60cb8061001d6000396000f30060606040526000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b11460465780636d4ce63c14606657600080fd5b3415605057600080fd5b60646004808035906020019091905050608c565b005b3415607057600080fd5b60766096565b6040518082815260200191505060405180910390f35b8060008190555050565b600080549050905600a165627a7a723058207f8df8712b0f800d4c4d86619816cad0db9ab064aa3fb9f6462be97920cc95de0029"
  
  > test_store_mini_contract = eth.contract(test_store_mini_abi)
  ```

  *Note: the binary contract data is a string starting with "0x"*

3. Check gas required by this contract

  ```js
  > eth.estimateGas({data: test_store_mini_bin})
  246585
  ```

4. Deploy the contract - use the base account for this example

  First unlock the account and set the 'default' account (needed to call contract methods):

  ```js
  > personal.unlockAccount(eth.accounts[0], "test")
  > eth.defaultAccount=eth.accounts[0]
  ```

  Deploy:
  
  ```js
  > test_store_mini_instance = test_store_mini_contract.new({
      from: eth.accounts[0],
      data: test_store_mini_bin,
      gas: 300000},
    dbg)
    
  DBG contract transaction sent hash:0x8f01a8a78229ea50a8bc0437a878a6dcf20658ac2ff2f6c5b169d2701317e4ad
  ```  
  
  This makes a 'create contract' transaction which will need to be mined:
  
  ```js
  > miner.start(1); admin.sleepBlocks(1); miner.stop()
  
  DBG contract mined address:0x038abb0656e213163e76ad4af3faaad90c6fbea5
  ```
  
  The contract is now deployed in the chain. **Write down the contract address** - it will be used for the lifetime of the contract.
  Note the contract address is built deterministically based on the creator and nonce:
  > sha3(rlp.encode([normalize_address(sender), nonce]))[12:]

  Notes:
  
    * the `dbg` callback function is defined in this doc (it is the one printing the "DBG" messages)
    * specify gas amount larger than the estimate
    * when running a new instance of the console you can recreate the JavaScript object:

      ```js
      my_new_instance=test_store_mini_contract.at("0x038abb0656e213163e76ad4af3faaad90c6fbea5")
      ```

5. Invoke contract methods

  There are several ways to invoke contract methods:
  
  a. Simply call using the JavaScript console

  The JavaScript console will execute the proper transaction underneath and return the transaction hash.  THe transaction will have to be mined in order to take effect on the chain.

  ```js
  > test_store_mini_instance.set(300)
  "0xc1be2f7b3e9f6a87d363528264a1343d469a9dc24c5ed8de620c7753ab914baf"
  ```
  Mine the transaction:
  
  ```js
  > miner.start(1); admin.sleepBlocks(1); miner.stop()
  ```
  
  Then verify that the contract account stored the data as requested:
  
  ```js
  > test_store_mini_instance.get()
  ```
  
  Note that the invokation of the _set_ method creates the following RPC API call:
  
  > {
  > "method":"eth_sendTransaction",  
  > "params":[{"data":"0x60fe47b1000000000000000000000000000000000000000000000000000000000000012c",
  > "from":"0xfeee7a4b7ee387b60aa4ffb383689656d1979188",
  > "to":"0x7631c363306420d2fa698441b1f44019012c8c2d"}]  
  > }

  Note an equivalent way of invoking the same method:

  ```js
  > test_store_mini_instance.set.sendTransaction(300, {from: eth.accounts[0]})
  ```

  b. Use the 'call' method

  The contract method is run in the local EVM but never translated into a transaction.
  
  ```js
  > var result = eth.call({"to":"0x7631c363306420d2fa698441b1f44019012c8c2d",
    "data":"0x60fe47b1000000000000000000000000000000000000000000000000000000000000012c"})
  > result
  0x // There was no return value
  ```
  
6. Trace the activity of the contract

Contract creation and contract method invocations are _transactions_ and they will be found in chain blocks.

Example _transaction_ and _transaction receipt_ for the invocation of the method _set_ above:

```js
> eth.getTransaction("0x38db5106c2d712ebb954fbeb7a9ff67279af13097b8a7a0e64b39fdd8a56cb43")
{
  blockHash: "0xbdc38f7388c1e46778b57b997bfa6fe948069d8bb133f352f013af7d11853c1d",
  blockNumber: 993,
  from: "0xfeee7a4b7ee387b60aa4ffb383689656d1979188",
  gas: 90000,
  gasPrice: 18000000000,
  hash: "0x38db5106c2d712ebb954fbeb7a9ff67279af13097b8a7a0e64b39fdd8a56cb43",
  input: "0x60fe47b1000000000000000000000000000000000000000000000000000000000000000b",
  nonce: 37,
  r: "0xd4fd7c588739f62ef426113379e70afdf6293fec3439ca7f13511040cab2d49d",
  s: "0x77c44f2be07f9d302c7f72c81570e2380638fccd7f01c2a215972d7a09bdb7cc",
  to: "0x7631c363306420d2fa698441b1f44019012c8c2d",
  transactionIndex: 0,
  v: "0x1d25dd",
  value: 0
}
> eth.getTransactionReceipt("0x38db5106c2d712ebb954fbeb7a9ff67279af13097b8a7a0e64b39fdd8a56cb43")
{
  blockHash: "0xbdc38f7388c1e46778b57b997bfa6fe948069d8bb133f352f013af7d11853c1d",
  blockNumber: 993,
  contractAddress: null,
  cumulativeGasUsed: 26621,
  from: "0xfeee7a4b7ee387b60aa4ffb383689656d1979188",
  gasUsed: 26621,
  logs: [],
  logsBloom: "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
  root: "0x7caf7c4155b68ad0e65ca37b3e81426155ad8194e08ea35f5478b5566de284eb",
  to: "0x7631c363306420d2fa698441b1f44019012c8c2d",
  transactionHash: "0x38db5106c2d712ebb954fbeb7a9ff67279af13097b8a7a0e64b39fdd8a56cb43",
  transactionIndex: 0
}
```

**Debug callback function**

```js
function dbg(err_, contract_) {
  if (!err_) {
    if (!contract_.address) {
      console.log("DBG contract transaction sent hash:" + contract_.transactionHash);
    } else {
      console.log("DBG contract mined address:" + contract_.address);
    }
  } else {
    console.log("DBG contract error:" + err_);
  }
}
```

## Troubleshooting

### Transactions get stuck
Transactions get stuck if 'out of gas' (and subsequent transactions have a higher nonce and will
not be executed until the first one clears).

```js
> eth.pendingTransactions
> tx = eth.pendingTransactions[0]
> tx.data = tx.input (note: strange you have to do this but you must have tx.data in order to 'send')
> tx.gas = tx.gas * 2 // note: you need more gas to prefer this transaction over the previous - nonce will stay the same
```

Also

```js
> txpool
```
  - note the queued and pending transactions;
  - if 'pending' is stuck - must resubmit as above
  - if 'queued' is stuck - check for discontinuity in the nonce (must sennd transactions to reach the nonce in queued in order for it to be scheduled as 'pending' then executed)

### Invoking contract methods fails: 'invalid address'

THe JavaScript API needs the ```eth.defaultAccount``` variable set to the sender address:

```js
> eth.defaultAccount=eth.coinbase
> personal.unlockAccount(eth.defaultAccount, "test")
```

### Transaction fails: log shows "invalid opcode"

> DEBUG[09-29|00:35:57] VM returned with error                   err="invalid opcode 0xfd"

Most likely the ABI and the binary data used to create the contract didn't match, or language features are not supported (if you compile a higher version of the language than the node runs).


## Debugging and test driven development `dapple`

TODO

