
***

#### Using the Command Line Interface (CLI)

> You'll most like only use the command line interface when you are adding new accounts or troubleshooting an issue. Most of the commands that you will send Frostybot would probably be via webhooks. That said, it is important to know that any command that can be sent over a webhook is also available in the CLI. You can manage your positions, see your balances, place orders and manage the Frostybot server on the CLI. To users who are not proficient with Linux, it can be a bit daunting at first, but once you learn the commands and syntax, you will come to find that the CLI can be an extremely powerful tool for trading. 
> For example, using the Frostybot CLI, you can place 10 layered orders between two price levels, along with stop loss and take profit orders, in a few seconds using a single command. Doing the same directly on the exchange would take a lot longer. 

#### Demonstration
> Let us do a small demo to show you what we're talking about:
>
> Firstly, we stop the Frostybot server and restart it in debug mode. This will allow us to see the live output of the log:
> ![](https://i.imgur.com/98aOw6o.png)
>
> Then, using a separate connection to the console, we can run the following command:
>
>     frostybot trade:myftxacc:long symbol=PRIV-PERP size=100 price=-1%,3%,10 stoptrigger=-5% profittrigger=+10% reduce=true
>
> _Note: It is assumed for the purpose of this demonstration that the API keys have already been properly configured in Frostybot. We'll get to that a little later in this documentation._
>
> **What this command is requesting Frostybot to do is this:**
> * Use the account I have configured in Frostybot called _myftxacc_, in which I have configured the API keys for an FTX subaccount
> * Create 10 buy orders, totalling $100 between 1% and 3% below current market price on the PRIV-PERP market on my FTX account
> * In addition to that, place a stop market order at 5% below market price using a reduce-only order
> * Place a take profit order, which is basically a reduce-only limit sell order, at 10% above the current market price. 
> * This is a total of 12 orders, executed using only a single command
>
> Here is the output from the debug log. As you can see, Frostybot is doing a lot of work in the background:
> ![](https://i.imgur.com/qKWfluO.png)
>
> And here are the orders on the Exchange chart:
> ![](https://i.imgur.com/QyCCo7k.png)
>
> The 12 orders we just placed can all be cancelled using a single command too:
>
>     frostybot trade:myftxacc:cancelall symbol=PRIV-PERP
>
> As you can see from this demonstration, Frostybot can be extremely powerful when used on the commandline. It is worthwhile to study the command syntax in the _Command Reference_ section of this manual to fully understand what Frostybot is capable of. 


#### Further Reading

> The Frostybot Command Reference portion of this manual delves into each available command, along with all of the supported parameters.

***
Continue to [Tradingview Webhooks](https://github.com/CryptoMF/frostybot-js/wiki/Using-Tradingview-Webhooks)

