## Introduction

Response format if successful: `{"error":false,"data":{...}}`

Response format if unsuccessful: `{"error":true,"error_type":"ERROR_TYPE","error_message":"..."}`

**ERROR_TYPE**: COMMON, POOL, MARKET, REWARD

## Coin types

Endpoint: /coins

Method: GET

Parameters: NONE

Example: https://minedin.herokuapp.com/api/coins

Sample Response:

`{"error":false,"data":[{"id":"BTC","name":"Bitcoin","symbol":"BTC","website":"https://bitcoin.org","enabled":false},{"id":"ETH","name":"Ethereum","symbol":"ETH","website":"https://www.ethereum.org","enabled":true},{"id":"XMR","name":"Monero","symbol":"XMR","website":"https://getmonero.org","enabled":true}]}`

## Pool types

Endpoint: /pools

Method: GET

Parameters: 

1. (string) coin - id of coin type

Example: https://minedin.herokuapp.com/api/pools?coin=ETH

Sample Response:

`{"error":false,"data":[{"id":"DWARFPOOL","name":"Dwarfpool","website":"https://dwarfpool.com"},{"id":"ETHERMINE","name":"Ethermine","website":"https://ethermine.org"},{"id":"NANOPOOL","name":"Nanopool","website":"https://nanopool.org"}]}`

## Market types

Endpoint: /markets

Method: GET

Parameters: NONE

Example: https://minedin.herokuapp.com/api/markets

Sample Response:

`{"error":false,"data":[{"id":"COIN_MARKET_CAP","name":"CoinMarketCap","website":"https://coinmarketcap.com"}]}`

## Reward types

Endpoint: /rewards

Method: GET

Parameters: NONE

Example: https://minedin.herokuapp.com/api/rewards

Sample Response:

`{"error":false,"data":[{"id":"WHAT_TO_MINE","name":"WhatToMine","website":"https://whattomine.com"}]}`

## Calculate earnings

Endpoint: /calculate

Method: GET

Parameters: 

1. (string) coin - id of coin type
2. (string) pool - id of pool type
3. (string) market - id of market type
4. (string) reward - id of reward type
4. (string) wallet_address - wallet address

Example: https://minedin.herokuapp.com/api/calculate?coin=ETH&pool=DWARFPOOL&market=COIN_MARKET_CAP&reward=WHAT_TO_MINE&wallet_address=4e2c24519354a63c37869d04cefb7d113d17fdc3

Sample Response:

`{"error":false,"data":{"coinBalance":1.13428587,"usdBalance":478.42363139208,"coinPrice":421.784,"estimatedReward":{"coinInfo":{"coinType":{"id":"ETH","name":"Ethereum","symbol":"ETH","website":"https://www.ethereum.org"},"blockTime":14.4496,"blockReward":2.91,"blockCount":5423228,"difficulty":3.13374508611158E+15,"networkHashrate":216874175486628},"reportedHashrate":1.737E+8,"rewardPerHour":0.000577,"rewardPerDay":0.013871,"rewardPerWeek":0.097097,"rewardPerMonth":0.41613,"rewardPerYear":5.062915}}`