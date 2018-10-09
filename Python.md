# Python
Required python version 3.6.x
[View Source](https://github.com/TEAM-C4B/pwneth/blob/master/pwneth.py)

## Dependencies
* web3
* solc
* beautifulsoap
* requests
## Installation
```
git clone https://github.com/TEAM-C4B/pwneth
export PYTHONPATH=Your_pwneth_Dir
```
## Functions
### Connection to server
> Connect to the server, you must obtain the API_KEY provided by [infura](https://infura.io).
* #### def mainnet(key)
    `mainnet(key)` is used to connect to the main network.

    * param

      `key` : User API KEY

    ```python
    def mainnet(key):
        return Web3(Web3.HTTPProvider("https://mainnet.infura.io/" + key))
    ```

* #### def ropsten(key)
    `ropsten(key)` is used to connect to the ropsten network.

    * param

      `key` : User API KEY

    ```python
    def ropsten(key):
        return Web3(Web3.HTTPProvider("https://ropsten.infura.io/" + key))
    ```

* #### def kovan(key)
    `kovan(key)` is used to connect to the kovan network.

    * param

      `key` : User API KEY

    ```python
    def kovan(key):
        return Web3(Web3.HTTPProvider("https://kovan.infura.io/" + key))
    ```

* #### def rinkeby(key)
    `rinkeby(key)` is used to connect to the rinkeby network.

    * param

      `key` : User API KEY

    ```python
    def rinkeby(key):
        return Web3(Web3.HTTPProvider("https://rinkeby.infura.io/" + key))
    ```

* #### def local(key)
    `local(key)` is used to connect to the local network.

    * param

      `key` : User API KEY

    ```python
    def local(ip, port):
        return Web3(HTTPProvider("http://" + ip + ":" + str(port)))
    ```
### Getting Information
* #### def get_storage_at(web3, addr, idx)
    `get_storage_at(web3, addr, idx)` is used to get storage variable.

    * param

      `web3` : Target Server

      `addr` : Target Address

      `idx` : Target Variable Index

    ```python
    def get_storage_at(web3, addr, idx):
        check_addr = web3.toChecksumAddress(addr)
        data = web3.eth.getStorageAt(check_addr, idx)
    
        return Web3.toHex(data)
    ```

* #### def get_bytecode(web3, addr)
    `get_bytecode(web3, addr)` is used to get bytecode.

    * param

      `web3` : Target Server

      `addr` : Target Address

    ```python
    def get_bytecode(web3, addr):
        data = web3.eth.getCode(addr)
    
        return Web3.toHex(data)
    ```

* #### def get_block(web3)
    `get_block(web3)` is used to get block.

    * param

      `web3` : Target Server

    ```python
    def get_block(web3):
        block = web3.eth.getBlock("latest")
    
        return block
    ```
### For transactions
* #### def create_contract(web3, file_name, contract_name, private_key)
    `create_contract(web3, file_name, contract_name, private_key)` is used to deploy solidity code.

    * param 

      `web3` : Target Server 

      `file_name` : Target File(.sol) Name

      `contract_name` : Deployed Contract Name

      `private_key` : User Private Key
      
    ```python
    def create_contract(web3, file_name, contract_name, private_key):
        compiled_sol = compile_source(open(file_name).read())
        contract_interface = compiled_sol["<stdin>:" + contract_name]
    
        contract = web3.eth.contract(abi=contract_interface["abi"], bytecode=contract_interface["bin"])
    
        acct = web3.eth.account.privateKeyToAccount(private_key)
    
        construct_txn = contract.constructor().buildTransaction({
    	    	    "from": acct.address,
    		    "nonce": web3.eth.getTransactionCount(acct.address)
        })
    
        signed = acct.signTransaction(construct_txn)
    
        print("Tx Hash : " + web3.eth.sendRawTransaction(signed.rawTransaction).hex())
    
        return contract
    ```

* #### def call_function(web3, private_key, to, value, call_func, *argv)
    `call_function(web3, private_key, to, value, call_func, *argv)` is used to call function in contract.

    * param

      `web3` : Target Server

      `private_key` : User Private Key

      `to` : Target Address

      `value` : Send Value

      `call_func` : Call Function Name

      `*argv` : Function Argument

    ```python
    def call_function(web3, private_key, to, value, call_func, *argv):
        name, code = parse_code(web3, to)
        compiled_sol = compile_source(Web3.toText(code))
        contract_interface = compiled_sol["<stdin>:" + Web3.toText(name)]
    
        contract = web3.eth.contract(abi=contract_interface["abi"],bytecode=contract_interface["bin"])
    
        acct = web3.eth.account.privateKeyToAccount(private_key)
        fun = contract.functions[call_func]
        tx = fun(*argv).buildTransaction({
            "from": acct.address,
            "to": to,
            "value": value,
            "nonce": web3.eth.getTransactionCount(acct.address)
        })
    
        signed = acct.signTransaction(tx)
    
        print("Tx Hash : " + web3.eth.sendRawTransaction(signed.rawTransaction).hex())
    
    ```

### For Code parsing

* #### def parse_code(web3, address):

  `parse_code(web3, address)` is used to parse code in [etherscan](https://etherscan.io).

  * param

    `web3` : Target Server

    `address` : Target Address

  ```python
  def parse_code(web3, address):
      version = web3.net.version
  
      if(version == "1"):
      	api_url = "https://api.etherscan.io/api?module=contract&action=getsourcecode&address=" + address
      elif(version == "3"):
      	api_url = "https://api-ropsten.etherscan.io/api?module=contract&action=getsourcecode&address=" + address
      elif(version == "42"):
      	api_url = "https://api-kovan.etherscan.io/api?module=contract&action=getsourcecode&address=" + address
      elif(version == "4"):
      	api_url = "https://api-rinkeby.etherscan.io/api?module=contract&action=getsourcecode&address=" + address
  
      r = requests.get(api_url)
      data = r.text.encode("utf-8")
  
      info = json.loads(data)["result"]
      name = info[0]["ContractName"].encode("utf-8")
      code = info[0]["SourceCode"].encode("utf-8")
  
      return name, code
  ```


