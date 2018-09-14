# Zero.conf Guide

Below contains information for additional configuration of the zcash.conf file.

## Network-Related Settings

	
###  testnet	
* Run on the test network instead of the real zcash network.
* `testnet=0`

---------------------

### regtest	
* Run a regression test network
* `regtest=0`

---------------------

### proxy	
* Connect via a SOCKS5 proxy
* `proxy=127.0.0.1:9050`

---------------------

### bind	
* Bind to given address and always listen on it. Use [host]:port notation for IPv6
* `bind=<addr>`

---------------------

### whitebind	
* Bind to given address and whitelist peers connecting to it. Use [host]:port notation for IPv6
* `whitebind=<addr>`

---------------------