
***

#### Introduction to Webhooks

> Firstly, it is worthwhile knowing exactly what a webhook is. A webhook is a method of exchanging data and events across different websites. Webhooks are often created by users who are not even affiliated with the websites involved in the data exchange. 
> A webhook typically consists of 3 main features:
> * A trigger (when must the webhook be executed)
> * A target URL (which website must be notified about the event)
> * A payload (What data must be sent along with the alert)
> 
> Frostybot listens on the URL http://\<your static ip\>/frostybot for incoming webhooks, and executes the commands it receives at this URL. Similarly, Frostybot uses webhooks to send notifications to Pushover, Telegram or Discord if you configure these notifications. Basically webhooks are a commonly used way that websites communicate with each other.

#### TradingView Webhook Example
> In TradingView you can specify a webhook URL on an alert. When the alert is triggered, Tradingview contacts the URL and sends it all the data in the alert's message box. Using these alert webhooks, Frostybot can receive commands from Tradingview to execute on the exchange when the alert is triggered in TradingView. Here is a screenshot of an example webhook configuration:
> 
> ![](https://i.imgur.com/ZbR22qE.png)
> 
> There are some things to take note of in the TradingView alert:
> * The Webhook URL consists of your static IP address (the one you configured on Lightsail), as well as the /frostybot endpoint path, which is Frostybots webhook listener. So the URL you enter here should be:
> ```
> http://\<your static ip\>/frostybot
> ```
> * The alert message box in this example contains 2 commands. The first command will cancel any existing open orders on BTC-PERP, and the second command will create a market long order for $100 of BTC-PERP. Each command **must** be on a new line in the message box _(Note: the size=100 parameter in the screenshot is actually on the second line, but has been wrapped due to the command not fitting on a single line)_
> * When using webhook commands, it is not necessary to add _frostybot_ in front of each command as you do on the CLI, because this is implied by using /frostybot in the webhook URL.

#### Advanced TradingView Pinescript Webhook Use Case
> By using webhooks, anything in TradingView that triggers an alert can also be used to execute commands and submit orders to your exchange. In this way TradingView becomes your strategy engine, and Frostybot becomes your execution engine. Therefore, any strategy in TradingView can be executed on your exchange via Frostybot.
> 
> Consider the strategy on the LINK-PERP chart below:
> 
> ![](https://i.imgur.com/EiAKDtB.png)
> 
> This strategy has 5 different possible order types:
> * Long Order
> * Short Order
> * Take Profit (close 30% of a position)
> * Reload Order (to add more to a position after a Take Profit)
> * Close (close 100% of a position)
>
> By using some custom PineScript, and TradingView's [strategy alerts](https://www.tradingview.com/support/solutions/43000481368-strategy-alerts/) feature. We can inject Frostybot commands into the strategy alert, thereby requiring only a single alert to execute all 5 of these order types.
> 
> Here is an example Pinescript snippet on how to use the _alert_message_ strategy parameter to tell Frostybot what to do via the _{{strategy.order.alert_message}}_ strategy alert variable:
> 
> ![](https://i.imgur.com/B8xvNx9.png)
> 
> Now, all that is needed in the alert configuration is this:
> 
> ![](https://i.imgur.com/L9QPugZ.png)
> 
> If used innovatively, this can be an extremely powerful feature to give you granular control over your exchange orders directly from Pinescript. The possibilities are endless!

#### Important Note Regarding the _syminfo.ticker_ variable in PineScript
> There is a caveat to this approach that you may have not considered. In Pinescript we are using the _syminfo.ticker_ variable to get the chart's ticker and use it for the _symbol_ parameter in the Frostybot commands. The problem with this is that the TradingView ticker is LINKPERP and the FTX exchange symbol is actually LINK-PERP (with a hyphen). Therefore, without any intervention, Frostybot will not be able to execute these orders as the FTX exchange will not know about the LINKPERP market (without the hyphen). To get around this sillyness, Frostybot has a symbol mapping feature. To map the LINKPERP from TradingView to the LINK-PERP from FTX, enter the following command on the CLI:
> 
>     frostybot symbolmap:add exchange=ftx symbol=LINKPERP mapping=LINK-PERP
> 

***
Continue to [REST API](https://github.com/CryptoMF/frostybot-js/wiki/REST-API)

Continue to [Frostybot Command Reference](https://github.com/CryptoMF/frostybot-js/wiki/Frostybot-Command-Reference)