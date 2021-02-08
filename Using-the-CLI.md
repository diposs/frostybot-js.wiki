
***

### Introduction to the Command Line Interface (CLI)

You'll most likely only use the command line interface when you are adding new accounts or troubleshooting an issue. Most of the commands that you will send Frostybot would probably be via webhooks. That said, it is important to know that any command that can be sent over a webhook is also available in the CLI. You can manage your positions, see your balances, place orders and manage the Frostybot server on the CLI. To users who are not proficient with Linux, it can be a bit daunting at first, but once you learn the commands and syntax, you will come to find that the CLI can be an extremely powerful tool for trading. 

### Linking Frostybot to Your Exchange

**Exchange API keys**

Frostybot uses API keys to communicate with your exchange. Before configuring an API key in Frostybot, you need to first create it on the exchange. The procedure for doing this varies from exchange to exchange, but in general, the key would need permission to read your account balance and create orders (trade) for the relevant subaccount that you would like to link to Frostybot. **Never** allow the API key permission to perform withdrawals.

Here is a screenshot of the New API Key window on FTX. You can create new API keys on the _Settings_ page on the exchange. You need to take note of the API key and secret, as this is what you will need to give to Frostybot.

![](https://i.imgur.com/cmQMomW.png)

**Account Stubs**

Because Frostybot can be connected to multiple exchanges and subaccounts, it is important to differenciate these accounts in Frostybot. This is done by means of the _stub_. A stub is a short, lowercase name that you can give to each account that you configure in Frostybot. You will need to use this stub with all subsequent trading commands so make sure that it is easy to remember. A stub must be lowercase, and cannot contain spaces or special characters.

**Add Account in Frostybot**

To configure the API key on Frostybot, use this command syntax:

    frostybot accounts:add stub=<stub> exchange=ftx apikey="<apikey>" secret="<secret>" subaccount="<FTX subaccount>"

So, to use the API keys that we created earlier as an example, the command would be like this:

    frostybot accounts:add stub=myftxalgosub exchange=ftx apikey="_deYv5EU9Q0KryQawU_H9-kaFDxmr31WgkNytWxt" secret="rgy_AZovEJRIuXH_6w2aKaR5YZvfvJgrfRfDYlIw" subaccount="Algo-Trading"

* The _stub_ parameter must be **unique** for every account that you configure in Frostybot. Adding new API keys with the same stub as an existing account will overwrite the account in Frostybot with the new API keys.
* The _subaccount_ parameter is only required when using a subaccount on FTX and is case-sensitive and must **exactly** match whatever the subaccount name is in FTX. The subaccount parameter is not required for other exchanges. If you are using FTX and want to link your main account to Frostybot, then leave out the subaccount parameter entirely.
* When adding a Binance account (Spot, Margin, USDT Futures or Coin-M Futures), the exchange must be "binance" and an additional "type" parameter must be provided for spot, margin, futures or coinm respectively. For example: 

    frostybot accounts:add stub=mybinanceacc exchange=binance type=futures)
* When adding BinanceUS, the exchange must be "binanceus" and no type parameter must be supplied.
* When adding a new account in Frostybot, the API key and secret will be automatically tested to ensure that they are able to access the exchange.

The output of the accounts:add command should look similar to this screenshot:

![](https://i.imgur.com/3GHnmYc.png)
_Note: This output format is called JSON, and is commonly used in API systems. More information about JSON can be found [here](https://www.json.org/json-en.html)_

Now that your account is created in Frostybot, you will be able to issue commands using that stub to get information about your account balance, current positions, orders, markets etc. Here are some examples using the _myftxalgosub_ stub that we just created:

    frostybot trade:myftxalgosub:balances                  (Will list the equity balances you have on the exchange)
    frostybot trade:myftxalgosub:markets                   (Will list info on all markets available on the exchange)
    frostybot trade:myftxalgosub:market symbol=BTC-PERP    (Will list info on the BTC-PERP market specifically)
    frostybot trade:myftxalgosub:positions                 (Will list info on all your current positions)
    frostybot trade:myftxalgosub:position symbol=XRP-PERP  (Will list info on XRP-PERP position specifically)
    frostybot trade:myftxalgosub:orders                    (Get list of orders from the exchange)
    frostybot trade:myftxalgosub:order status=open         (Get list of open orders)

**Remove Account in Frostybot**

If you would like to remove an account from Frostybot, use this command syntax:

    frostybot accounts:delete stub=<stub>

### Demonstration
Now, let's do a small demo to show you the power of the Frostybot CLI

Firstly, we stop the Frostybot server and restart it in debug mode. This will allow us to see the live output of the log:
![](https://i.imgur.com/98aOw6o.png)

Then, using a separate connection to the console, we can run the following command:

    frostybot trade:myftxalgosub:long symbol=PRIV-PERP size=100 price=-1%,3%,10 stoptrigger=-5% profittrigger=+10% reduce=true

**What this command is requesting Frostybot to do:**
* Use the account I have configured in Frostybot called _myftxalgosub_, in which I have configured the API keys for an FTX subaccount
* Create 10 buy orders on the PRIV-PERP market, totalling $100, layered between 1% and 3% below the current market price
* In addition to that, place a stop market order at 5% below market price using a reduce-only order
* Place a take profit order, which is basically a reduce-only limit sell order, at 10% above the current market price. 
* This is a total of 12 orders, executed using only a single command

Here is the output from the debug log. As you can see, Frostybot is doing a lot of work in the background:
![](https://i.imgur.com/qKWfluO.png)
_(Tip: Right-click on the image and open it in a new tab to make it easier to read)_

And here are the orders on the Exchange chart:
![](https://i.imgur.com/QyCCo7k.png)

The 12 orders we just placed can all be cancelled using a single command too:

    frostybot trade:myftxalgosub:cancelall symbol=PRIV-PERP

As you can see from this demonstration, Frostybot can be extremely powerful when used on the commandline. It is worthwhile to study the command syntax in the _Command Reference_ section of this manual to fully understand what Frostybot is capable of. 


### Further Reading

The Frostybot Command Reference portion of this manual delves into each available command, along with all of the supported parameters.

***
Continue to [Tradingview Webhooks](https://github.com/CryptoMF/frostybot-js/wiki/Using-Tradingview-Webhooks)

Continue to [Frostybot Command Reference](https://github.com/CryptoMF/frostybot-js/wiki/Frostybot-Command-Reference)

