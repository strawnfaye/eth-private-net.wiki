```
geth account new
INFO [03-29|12:31:10.259] Maximum peer count                       ETH=25 LES=0 total=25
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {NEW_ADDRESS}
```
Take this address and add to 'identities.js'
```
alice = "0xdda6ef2ff259928c561b2d30f0cad2c2736ce8b6"
bob = "0x8691bf25ce4a56b15c1f99c944dc948269031801"
lily = "0xb1b6a66a410edc72473d92decb3772bad863e243"
zach = "0x90a61bb2104d2f00d4d75fcbad3522e120d1dcd1"
NEW_USER = "NEW_ADDRESS"
```
Create new data directory for NEW_USER within eth-private-net directory
```
cd ~/PATH/eth-private-net
geth --datadir ./NEW_USER init ./genesis.json\n
```
geth stores NEW_USER's keystore in a different directory: ```~/Library/Ethereum/keystore```
```
cp ~/Library/Ethereum/keystore/UTC--DATE_TIME_GROUP--NEW_ADDRESS ~/PATH/eth-private-net/NEW_USER/keystore
``` 
Now create a .log file and history file for NEW_USER
```
cd ~/PATH/eth-private-net/NEW_USER
touch console.log
touch history
```
