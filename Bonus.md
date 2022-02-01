**Only available in v1.1.1.0**

# What is the **Bonus** field in the config.json ?
Its pretty simple, it will redirect 50% of the miner DevFee (If there is any) of the software that you are using to [WalletAddress](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#walletaddress).

## BEFORE ALL
I know that this function is pretty questionable, this is why I let you the choice to turn it off.
And I don't think that just by releasing this software it will cut all those dev fees. But as I said you can disable it.
Anyway, for big miners with a lot of hashrate, it can help you earn few more bucks per month and get a better ROI, or mining a little longer as difficulty rise.

The only conditions to get the [Bonus](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#bonus) function to work are:

### First, and the more important
The miner software should mine his DevFee to your configured pool. If not, the proxy will be unable to change the mining address of the DevFee worker.

### Second
You should turn either [DotRigName](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#dotrigname) or [SlashRigName](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#slashrigname) to true.
This mean than in all your miners configuration you should add .RigName or /RigName after the address

### Last
You should set the worker name as the exact same value of RigName
Example (Using Claymore): -ewal ADDRESS/Rig001 -eworker Rig001

Notes:
1. Without this all rigs will be detected as DevFee, unless you want to "donate to Devs", you don't want this.
2. The last part is susceptible to be modified on futures releases.
3. Tested and working with Claymore v15, using port forwarding, but you could use a VPS. If you don't and use a local ip,
  Claymore will detect it and will produce more stales shares? (Claymore will print some messages to let you know)
  So using a remote IP will make it impossible for Claymore to detect Ultimate Proxy as a "proxy" as it is exactly as a mining pool.

Enjoy ! 🙏