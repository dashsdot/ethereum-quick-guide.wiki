# Developing apps - `geth` and `solidity`

## Basics

TODO

## Solidity - compile, deploy and run

Install solc - <http://solidity.readthedocs.io/en/develop/installing-solidity.html>

### Step by step sample

1. Compile `test_store_mini.sol`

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
  
  This makes a 'content create' transaction which will need to be mined:
  
  ```js
  > miner.start(1); admin.sleepBlocks(1); miner.stop()
  
  DBG contract mined address:0x038abb0656e213163e76ad4af3faaad90c6fbea5
  ```
  
  The contract is now deployed in the chain. Write down the contract address - it will be used for the lifetime of the contract.

  Notes:
  
    * the `dbg` callback function is defined in this doc (it is the one printing the "DBG" messages)
    * specify gas amount larger than the estimate

5. Invoke contract methods

  ```js
  > test_store_mini_instance.set(300)
  "0xc1be2f7b3e9f6a87d363528264a1343d469a9dc24c5ed8de620c7753ab914baf"
  ```
  This makes a transaction containing the method call which needs to be mined:
  
  ```js
  > miner.start(1); admin.sleepBlocks(1); miner.stop()
  ```
  
  Then verify that the contract account stored the data as requested:
  
  ```js
  > test_store_mini_instance.get()
  ```

**Debug callback**
```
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


Invoking contract methods - 'invalid address'

```js
> eth.defaultAccount=eth.coinbase
> personal.unlockAccount(eth.defaultAccount, "test")
```

## Debugging and test driven development `dapple`

TODO

