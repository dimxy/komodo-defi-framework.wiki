### Examples for sign_raw_transaction MM2 RPC

**Example for UTXO Coin**<br>
Enable UTXO coin:
```
curl --url "http://127.0.0.1:7783" --data '{
	"userpass": "some_password",
	"coin": "tBTC",
	"method": "electrum",
	"servers": [
		{"url": "electrum1.cipig.net:10001"},
		{"url": "electrum2.cipig.net:10001"},
		{"url": "electrum3.cipig.net:10001"}
	],
	"required_confirmations":10,
	"requires_notarization":true,
	"mm2":1
}'
```

Call sign_raw_transaction for UTXO coin:
```
curl --url "http://127.0.0.1:7783" --data '{ 
  "userpass": "some_password",
  "mmrpc":"2.0",
  "id": 0,
  "method": "sign_raw_transaction",
  "params": {
     "coin": "tBTC",
     "type": "UTXO",
     "tx": {
         "tx_hex": "02000000010d23d763f12d77a337cc16df2696ac3f48552dda373c9977fa1f5dd8d5025cb20100000000fdffffff01f40100000000000016001488accd2145b7232b958db5cdf09336ad619541e200000000",
         "prev_txns": [{
                "tx_hash": "0d23d763f12d77a337cc16df2696ac3f48552dda373c9977fa1f5dd8d5025cb2",
                "index": 1,
                "script_pub_key": "001449e3b6b4684c4d4a914b29411af51843c59bfff0",
                "amount": 0.00001000
         }]
      }
   }
}'
```

**Example for ETH Coin**<br>

Enable ETH coin:
```
curl --url "http://127.0.0.1:7783" --data '{
        "userpass": "Ent3r_Un1Qu3_Pa$$w0rd",
	"coin": "ETH",
	"method": "electrum",
	"urls": [ "http://195.201.137.5:8545" ],
	"mm2":1,
	"swap_contract_address": "0x83965c539899cc0f918552e5a26915de40ee8852"
	
}'
```

Call sign_raw_transaction for ETH coin:<br>
```
curl --url "http://127.0.0.1:7783" --data '{ 
  "userpass": "some_password",
  "mmrpc":"2.0",
  "id": 0,
  "method": "sign_raw_transaction",
  "params": {
     "coin": "ETH",
     "type": "ETH",
     "tx": {
        "to": "0x7Bc1bBDD6A0a722fC9bffC49c921B685ECB84b94",
        "value": "0x1000",
        "gas_limit": "21000"
     }
  }
}'
```
