# How to setup Ultimate Proxy
1. [📁 Download](#download)
2. [⚙ Configure](#configure)
3. [🚀Run](#run)
    - [Windows](#windows)
    - [Linux](#linux)
4. [🔌 Connect](#connect)
5. [📊 Monitor](#monitor)

## Download
All platforms (Windows/Linux): 

[Latest release](https://github.com/romslf/Ultimate-Proxy/releases/latest)

[All releases](https://github.com/romslf/Ultimate-Proxy/releases)

## Configure
> For more information about each parameter, please click on it, or browse them all [here](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation)

> ℹ If you made a mistake or deleted your config, just run **UltimateProxy.exe** and it will create a default one for you.

With a text editor, open `config.json`, then:
1. Edit [Coin](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#coin) to the crypto that you want to mine. _(Please see [Coin](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#coin) to know wich values are availaible)_
2. Edit [WalletAddress](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#walletaddress) with you personal [Coin](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#coin) address.
3. If [Bonus](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#bonus) is `true`:
    * **Local network**: then you need to read [this](https://github.com/romslf/Ultimate-Proxy/wiki/bonus).
    * **From a VPS**: Just make sure that [DotRigName](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#dotrigname) or [SlashRigName](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#slashrigname) is true. And that you miner config look like the following example (Claymore v15): `-ewal YOUR_ADDRESS.Rig001 -eworker Rig001` or `-ewal YOUR_ADDRESS/Rig001 -eworker Rig001`
    * Or set it to false if you want

## Run
**I Highly recommend to use a process manager like [PM2](https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/) to handle crash or computer/VM reboot.**

Get inside the root Ultimate Proxy folder and do one of the following:

### Windows
* Double click the `UltimateProxy.exe` (This will load `config.json`)
* Using a terminal like `cmd.exe`, type `UltimateProxy.exe` (This will load `config.json`)
* Using a terminal like `cmd.exe`, type `UltimateProxy.exe myConfigName.json` (This will load `myConfigName.json`)
* Create a `start-COIN.cmd` and write the following in `UltimateProxy.exe myCoinConfig.json`, you can create a shortcut of this file (This will load `myCoinConfig.json`)

### Linux
1. Install [Mono](https://www.mono-project.com/download/stable/#download-lin). _This will let you run the same .exe as Windows on Linux._

2. Install **screen** using your package manager, for Ubuntu `sudo apt install screen`. _This will help you to run Ultimate Proxy in background and manage multiple instances._

3. Create a new screen, use `screen -S Name`

4. Run one of the following
    * `mono UltimateProxy.exe` (This will load `config.json` or create it and ask you to edit it)
    * `mono UltimateProxy.exe myConfigName.json` (This will load `myConfigName.json`)

5. To exit the screen without closing Ultimate Proxy, press `Ctrl + a + d`, to exit the screen and close Ultimate Proxy, press `Ctrl + c`

6. To list all screens use `screen -ls`. To get back to a screen, use `screen -r Name`

# Connect
In your miner configuration, just replace your current pool by `youProxyIp:ProxyPort` (Be sure to use [ProxyPort](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#proxyport) and not [StatsPort](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#statsport))

# Monitor
## Online dashboard interface (from v1.3.2.1)
A free online dashboard is available to monitor an unlimited number of proxies at once.

You can find it here: [https://up.pragma-solutions.fr/](https://up.pragma-solutions.fr/)

First it will bring you to the 'proxies' page, you need to enter a name, your proxy ip (`http://localhost` if the proxy is on the machine from wich you access the dashboard, or preceded by `https://` if behind a reverse proxy), finally the ApiPort that you configured (4445 by default). 

Then hit save, now you can go back to the dashboard page, you can see all your connected workers as well as an estimate earning.

## In Software
1. Pressing H key when in UltimateProxy.exe will print you all shortcuts
2. Pressing M key will display you per miner and total statistics

## From another computer in localnetwork or behind a reverse proxy
If you enabled [StatsServer](https://github.com/romslf/Ultimate-Proxy/wiki/Configuration-Documentation#statsserver), you should be able to access:
1. `youProxyIp:StatsPort/console`, to get the last logs of UltimateProxy
2. `youProxyIp:StatsPort/miners`, to get all miners statistics (For both online/offline miners)