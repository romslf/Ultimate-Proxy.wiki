# Configuration file
> You will find here a description of each parameter available in the "config.json".

1. [Allowed addresses](#allowedaddresses)
2. [Pool list](#poollist)
3. [Ratio window time](#ratiowindowtimehours)
4. [Proxy port](#proxyport)
5. [API server](#apiserver)
    - [API port](#statsport)
6. [Coin](#coin)
    - [Replace wallet](#replacewallet)
    - [Wallet address](#walletaddress)
7. [Worker](#worker)
8. [Email](#worker)
9. [Rig statistics](#rigstats)
    - [Rig statistics interval](#stastintervalseconds)
10. [Check update](#checkupdate)
11. [Log to file](#log)
12. [Debug](#debug)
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
 2. Ratio is used for switching between pools, the value is in % of the 'RatioWindowTimeHours'. Use 0 if you want the pool to be a failover pool. 
 3. **Ratio shoud be equal to 100%.** if you want switching between pools.
 3. **Ratio shoud be equal to 0%.** if you just want failovers.
 3. See [RatioWindowTimeHours](#RatioWindowTimeHours)
* **Examples**:
```
  "poolList": [
    { // First Switching Pool
      "poolAddress": "eu-eth.hiveon.net",
      "poolPort": 14444,
      "ratio": 50 // If RatioWindowTimeHours is equal to 24H, you will mine 12H before switching to the next pool
    },
    { // Second Switching Pool
      "poolAddress": "eth-eu1.nanopool.org",
      "poolPort": 9443,
      "ratio": 50
    }
  ],
```
```
  "poolList": [
    { // Default Pool
      "poolAddress": "eu-eth.hiveon.net",
      "poolPort": 14444,
      "ratio": 0 // No switching if ratio is 0
    },
    { // Failover pool
      "poolAddress": "eth-eu1.nanopool.org",
      "poolPort": 9443,
      "ratio": 0
    }
  ],
```

## RatioWindowTimeHours
* **Type**: Integer
* **Description**: The window time used for switching in hour. 
* **Example**:
```
  "RatioWindowTimeHours": 24
```

## ProxyPort
* **Type**: Integer
* **Description**: The stratum port where you will connect your miners.
* **Example**:
```
  "ProxyPort": 4444
```

***

## ApiServer
* **Type**: Boolean
* **Description**: Enable the statistic server.
* **Notes**:
 1. It will listen on `yourProxyIP:StatsPort`.
 2. Endpoints are `/console` and `/miners`.
 3. `/console` Display an emulation of the proxy console.
 4. `/miners` Return workers in JSON format
* **Example**:
```
  "ApiServer": true,
```

## ApiPort
* **Type**: Integer
* **Description**: The statistic server port.
* **Notes**:
 1. It should be different from the ProxyPort.
 2. Be sure to don't use an used port too.
* **Example**:
```
  "StatsPort": 4445,
```

***

## Coin
* **Type**: String
* **Description**: The coin you want to mine.
* **Notes**:
 1. Support the following values: ETH, ETC, BEAM.
* **Example**:
```
  "Coin": "ETH",
```

## Worker
* **Type**: String
* **Description**: Worker name that the proxy should send.
* **Notes**:
 1. If set to null the worker name reported by the connected miner will be used instead.
* **Example**:
```
  "Worker": "UltimateProxy",
```

## Email
* **Type**: String
* **Description**: Email that the proxy should send.
* **Notes**:
 1. If set to null the email reported by the connected miner will be used instead.
* **Example**:
```
  "email": "e@example.com",
```

## ReplaceWallet
* **Type**: Boolean
* **Description**: Enable the replacement of miner wallet address by the provided [Wallet](#wallet) on login.
* **Example**:
```
  "ReplaceWallet": true,
```

## Wallet
* **Type**: String
* **Description**: The wallet address you want all you miners to be rewarded on.
* **Example**:
```
  "Wallet": "0xEA674fdDe714fd979de3EdF0F56AA9716B898ec8",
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

## checkUpdate
* **Type**: Boolean
* **Description**: Check update at startup
* **Notes**:
 1. It will display release notes and a download link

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