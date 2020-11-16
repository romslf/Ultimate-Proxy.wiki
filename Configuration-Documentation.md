# Configuration file
> You will find here a description of each parameter available in the "config.json".

1. [Allowed adrresses](#allowedaddresses)
2. [Pool list](#poollist)
3. [Proxy port](#proxyport)
4. [Statistic server](#statsserver)
    - [Statistic port](#statsport)
5. [Coin](#coin)
    - [Replace wallet](#replacewallet)
    - [Wallet Address](#walletaddress)
6. [Zilliqa mode](#zilmode)
    - [Zilliqa Address](#ziladdress)
7. [Rig statistics](#rigstats)
    - [Rig statistics interval](#stastintervalseconds)
8. [**BONUS**](#bonus)
    - [Dot rig name](#dotrigname)
    - [Slash rig name](#slashrigname)
9. [Log to file](#log)
10. [Debug](#debug)
***

## allowedAddresses
* **Type**: Array of String
* **Description**: The allowed addresses that can connect to Ultimate Proxy.
* **Example**:
```
"allowedAddresses": [
  "127.0.0.1",   // Same computer
  "0.0.0.0",     // All computers of the network. WARNING: You shouldn't use it if you use "Port fowarding"
  "192.168.0.1"  // One computer of your local network
],
```

## poolList
* **Type**: Array of Object
* **Description**: The mining pools you want to mine on.
* **Notes**:
 1. The 1st is the default, the others are failover pools.
 2. Failover is working only for first connection now. So be sure to set a failover in your miner config just in case.
* **Example**:
```
  "poolList": [
    { // Default
      "poolAddress": "eu-eth.hiveon.net",
      "poolPort": 14444
    },
    { // 1st failover
      "poolAddress": "eth-eu1.nanopool.org",
      "poolPort": 9443
    }
  ],
```

## ProxyPort
* **Type**: Integer
* **Description**: The stratum port where you will connect your miners.
* **Example**:
```
  "ProxyPort": 4444
```

***

## StatsServer
* **Type**: Boolean
* **Description**: Enable the statistic server.
* **Notes**:
 1. It will listen on `yourProxyIP:StatsPort`.
 2. Endpoints are `/console` and `/miners`.
* **Example**:
```
  "StatsServer": true,
```

## StatsPort
* **Type**: Integer
* **Description**: The statistic server port.
* **Notes**:
 1. It should be different from the ProxyPort.
 2. Be sure to don't use an used port too.
* **Example**:
```
  "StatsPort": 5555,
```

***

## Coin
* **Type**: String
* **Description**: The coin you want to mine.
* **Notes**:
 1. The first release support the following values: ETH, ETC, UBQ, EXP.
 2. Next release should allow all Ethash coins. Will see for other algos too.
* **Example**:
```
  "Coin": "ETH",
```

## ReplaceWallet
* **Type**: Boolean
* **Description**: Enable the replacement of miner wallet address by the provided [WalletAddress](#walletaddress) on login.
* **Example**:
```
  "ReplaceWallet": true,
```

## WalletAddress
* **Type**: String
* **Description**: The wallet address you want all you miners to be rewarded on.
* **Example**:
```
  "WalletAddress": "0xEA674fdDe714fd979de3EdF0F56AA9716B898ec8",
```

***

## ZilMode
* **Type**: Boolean
* **Description**: Enable the Ethash+ZIL mining mode.
* **Notes**:
 1. You should provide a valid ZilAddress
 2. You will mine ZIL for few minutes every ~2H, and come back to Ethash
* **Example**:
```
  "ZilMode": true,
```

## ZilAddress
* **Type**: String
* **Description**: The wallet address you want all you miners to be rewarded on for Zilliqa mode.
* **Example**:
```
  "ZilAddress": "zil1usg6kugevext4etlvasps50dczx9dxs0y38y05",
```

***

## RigStats
* **Type**: Boolean
* **Description**: Enable the statistics printing in console.
* **Example**:
```
  "RigStats": true,
```

## StatsIntervalSeconds
* **Type**: Integer
* **Description**: The number of time between each log of statistics in seconds.
* **Example**:
```
  "StatsIntervalSeconds": 300, // 5 minutes
```

***

## Bonus
* **Type**: Boolean
* **Description**: Enable the Bonus mode.
* **Notes**:
 1. This will save you 50% of the DevFee from some mining software.
 2. See [Bonus](https://github.com/romslf/Ultimate-Proxy/wiki/bonus) for more information on how to make it work.
* **Example**:
```
  "Bonus": true,
```

## DotRigName
* **Type**: Boolean
* **Description**: Enable DotRigName
* **Notes**:
 1. When using this your miner config should set a worker name and add /workerName after your address. (Ex: -ewal ADDRESS/MyWorker -eworker MyWorker)
 2. This help detecting DevFee
* **Example**:
```
  "DotRigName": true,
```

## SlashRigName
* **Type**: Boolean
* **Description**: Enable SlashRigName
* **Notes**:
 1. When using this your miner config should set a worker name and add /workerName after your address. (Ex: -ewal ADDRESS/MyWorker -eworker MyWorker)
 2. This help detecting DevFee
* **Example**:
```
  "SlashRigName": true,
```

***

## log
* **Type**: Boolean
* **Description**: Enable logging to file
* **Notes**:
 1. You shouldn't use it in production
* **Example**:
```
  "log": false,
```

## debug
* **Type**: Boolean
* **Description**: Enable debug message in console.
* **Notes**:
 1. You shouldn't use it in production
* **Example**:
```
  "debug": false,
```