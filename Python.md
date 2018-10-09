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
TODO: add path 
```
## Functions
### Connection to server
> Connect to the server, you must obtain the API_KEY provided by [https://infura.io](https://infura.io).
* #### def mainnet(key)
    `mainnet(key)` is used to connect to the main network.

    ```python
    def mainnet(key):
        return Web3(Web3.HTTPProvider("https://mainnet.infura.io/" + key))
    ```
* #### def ropsten(key)
    `ropsten(key)` is used to connect to the ropsten network.

    ```python
    def ropsten(key):
        return Web3(Web3.HTTPProvider("https://ropsten.infura.io/" + key))
    ```
* #### def kovan(key)
    `kovan(key)` is used to connect to the kovan network.

    ```python
    def kovan(key):
        return Web3(Web3.HTTPProvider("https://kovan.infura.io/" + key))
    ```
* #### def rinkeby(key)
    `rinkeby(key)` is used to connect to the rinkeby network.

    ```python
    def rinkeby(key):
        return Web3(Web3.HTTPProvider("https://rinkeby.infura.io/" + key))
    ```
* #### def local(key)
    `local(key)` is used to connect to the local network.

    ```python
    def local(ip, port):
        return Web3(HTTPProvider("http://" + ip + ":" + str(port)))
    ```