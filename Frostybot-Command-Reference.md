---

### <a name="structure">Command Structure

> Each Frostybot command consists of the command, along with required and optional parameters for the command. Commands can be given to Frostyot in both inline format, and JSON format.
> 
> An example of a command in inline format:
>     
>     frostybot trade:mysubacc:buy symbol=BTC-PERP size=200
>     
> 
> Here is the same command in JSON format:
>     
>     {
>        "command": "trade:mysubacc:buy",
>        "symbol":  "BTC-PERP",
>        "size":    200
>     }
>     
> The actual "command" portion of the command (in this case _trade:mysubacc:buy_) normally consists of 2 or 3 parts, separated by a colon:  
> 
> * **trade** :  This is the Frostybot module to load
> * **mysubacc** : This is the account stub to use for this command
> * **buy** : This is the actual module action to perform
> 
> Note: Instead of including the _stub_ in the command as shown above, you can also provide it as a parameter instead, like this:
> 
>      frostybot trade:buy stub=mysubacc symbol=BTC-PERP size=200
> 
> In this reference manual we will list each command available in Frostybot, along with the parameters that are required or optional.


### <a name="accounts"></a>Account Management

These commands in the <i>accounts</i> module are used for managing the exchange accounts configured in Frostybot

> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=8 valign=top>accounts:add</td>
>     <td rowspan=8 valign=top>Add a new account stub to Frostybot</td>
>    </tr>
>    <tr>
>     <td><b>stub<b/></td>
>     <td>Yes</td>
>     <td>The stub for the account. Should be short, lowercase and should not contain any spaces or special characters</td>
>    </tr>
>    <tr>
>     <td><b>exchange</b></td>
>     <td>Yes</td>
>     <td>The exchange to connect to. Only <i>"ftx"</i>, <i>"binance"</i>, <i>"bitmex"</i> and <i>"deribit"</i> are currently supported</td>
>    </tr>
>    <tr>
>     <td><b>apikey</b></td>
>     <td>Yes</td>
>     <td>The API key to use to connect to the exchange</td>
>    </tr>
>    <tr>
>     <td><b>secret</b></td>
>     <td>Yes</td>
>     <td>The API secret to use to connect to the exchange</td>
>    </tr>
>    <tr>
>     <td>description</td>
>     <td>No</td>
>     <td>An optional informative description for this exchange</td>
>    </tr>
>    <tr>
>     <td>type</td>
>     <td>Only for Binance</td>
>     <td>When exchange=binance, then this paramter must be provided to tell Frostybot which Binance exchange to connect to. Must be one of <i>"spot"</i> or <i>"futures"</i></td>
>    </tr>
>    <tr>
>     <td>subaccount</td>
>     <td>Only for FTX</td>
>     <td>The name of the subaccount you wish to use. This parameter is case sensitive. Omit this parameter to use the main account.</td>
>    </tr>
>   <tr>
>     <td>accounts:get</td>
>     <td>Retrieve an account from Frostybot. <br /><i>Note: The API key and secret are redacted for security reasons.</i></td>
>     <td><b>stub<b/></td>
>     <td>Yes</td>
>     <td>The account stub to retrieve</td>
>    </tr>
>   <tr>
>     <td>accounts:test</td>
>     <td>Test the API key and secret to ensure that you are able to connect to the exchange</td>
>     <td><b>stub<b/></td>
>     <td>Yes</td>
>     <td>The account stub to test</td>
>    </tr>
>   <tr>
>     <td>accounts:delete</td>
>     <td>Delete account stub from Frostybot</td>
>     <td><b>stub<b/></td>
>     <td>Yes</td>
>     <td>The account stub to delete</td>
>    </tr>
> </table>

### <a name="info"></a>Exchange Information

These commands in the <i>trade</i> module are used for obtaining information from the exchange about your current balances, markets, positions and orders.

#### <a name="info_balances"></a>Account Balances
> 
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td>trade:balances</td>
>     <td>Get current equity balances from the exchange</td>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange.<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:balances</i>, then it is not required as a parameter</i></td>
>    </tr>
> </table>

#### <a name="info_markets"></a>Market Information 
> 
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td>trade:markets</td>
>     <td>Get a list of markets supported by this exchange</td>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange.<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:markets</i>, then it is not required as a parameter</i></td>
>    </tr>
>   <tr>
>     <td rowspan=3>trade:market</td>
>     <td rowspan=3>Get information for a specific market symbol</td>
>    </tr>
>    <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange</td>
>    </tr>
>    <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you would like to retrieve information for</td>
>    </tr>
> </table>

#### <a name="info_positions"></a>Open Positions 
Note: Non-stablecoin spot balances will also be shown as emulated positions. This is to allow the Frostybot trade logic to work on these balances as well. For example, if you wanted to sell all your spot ETH for USD, you could use:
```
   frostybot trade:<stub>:close symbol=ETH/USD.
```
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td>trade:positions</td>
>     <td>Get a list of current open positions from the exchange</td>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:positions</i>, then it is not required as a parameter</i></td>
>    </tr>
>   <tr>
>     <td rowspan=3>trade:position</td>
>     <td rowspan=3>Get position information for a specific market symbol</td>
>    </tr>
>    <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange</i></td>
>    </tr>
>    <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you would like to get your position information for</td>
>    </tr>
> </table>

#### <a name="info_orders"></a>Order Information
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=4>trade:orders</td>
>     <td rowspan=4>Get a list of orders from the exchange</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:orders</i>, then it is not required as a parameter</i></td>
>    </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for which you would like to retrieve orders.</td>
>    </tr>
>   <tr>
>     <td><b>status</b></td>
>     <td>No</td>
>     <td>An optional parameter to retrieve orders with a specific status, for example status=open. Can be one of <i>"open"</i>, <i>"closed"</i> or <i>"cancelled"</i></td>
>    </tr>
> </table>


### <a name="trade"></a>Trading

These commands in the <i>trade</i> module are used for creating orders on the exchange, and includes commands such as long, short, buy, sell, close, takeprofit, stoploss, trailstop and cancel.

#### <a name="trade_longshort"></a>Long and Short Commands
The parameters for Long and Short commands are identical. The only difference is that, if you would like your orders to be limit orders, the price needs to be below market price for long and above market price for short orders. This affects the relative price parameters. For long orders you want the relative prices to start with "-" (below market price) and for short orders you want the relative prices to start with "+" (abve market price).
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=12 valign="top" align="center">trade:long <i>or</i> trade:short</td>
>     <td rowspan=12 valign="top">Execute the required buy or sell orders so that your position size equals the size requested.</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:long</i> or <i>trade:&lt;stub&gt;:short</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td>base</td>
>     <td rowspan=5>One of<br />these is<br />required</td>
>     <td>Resultant position size provided in the market's <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the total position size you would like to have, measured in ETH</td>
>   </tr>
>   <tr>
>     <td>quote</td>
>     <td>Resultant position size provided in the market's <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the total position size you would like to have, measured in BTC</td>
>   </tr>
>   <tr>
>     <td>usd</td>
>     <td>Resultant position size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the total position size you would like to have, measured in USD. Frostybot will automatically use the BTC/USD or ETH/USD market information to calculate the order sizes.</td>
>   </tr>
>   <tr>
>     <td>size</td>
>     <td>Resultant position size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the resultant position size will be $500</li><li><b>Factored Sizing:</b> If size=2x, then the resultant position size will be calculated at double the current account balance.</li><li><b>Percentage Sizing:</b> If size=150%, then the resultant position size will be calculated at 1.5 times the current account balance.</li><li><b>Relative Sizing:</b> If size=+200 then the current position size will be increased by $200. Conversely, if size=-200 then the current position size will be decreased by $200.</li></ul></td>
>   </tr>
>   <tr>
>     <td>scale</td>
>     <td>When provided, the current position size will be scaled by this value. For example, if scale=1.1, then the current position will be increased by 10%. If scale=0.9 then the current position size will be decreased by 10%.</td>
>   </tr>
>   <tr>
>     <td>maxsize</td>
>     <td>Recommended if sizing is relative</td>
>     <td>When using relative sizing (beginning with +) to increase your position size, this parameter limits the maximum size that your position is allowed to grow to. This is especially useful when using pyramiding, to ensure that you do not accidentally go beyond your acceptable risk level.</td>
>   </tr>
>   <tr>
>     <td>price</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If price=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If price=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH <i>below</i> the current market price (for long orders). If the price=+0.5 then the price will be 0.5 ETH <i>above</i> the current market price (for short orders).</li><li><b>Relative Percentage:</b> If price=-1%, then the price will be calculated at 1% <i>below</i> the current market price (for long orders). If price=+1%, then the price will be calculated at 1% <i>above</i> the current market price (for short orders).</li><li><b>Layered Absolute:</b> If price=8000,8100,5 then 5 orders will be created, equally spaced between $8000 and $8100</li><li><b>Layered Relative:</b> If price=-10,80,6 then 6 orders will be created, equally spaced between $10 and $80 <i>below</i> market price (for long orders). If price=+10,80,6 then 6 orders will be created, equally spaced between $10 and $80 <i>above</i> market price (for short orders).</li><li><b>Layered Relative Percentage:</b> If price=-1%,5%,10 then 10 orders will be created, equally spaced between 1% and 5% <i>below</i> current market price (for long orders). If price=+1%,5%,10 then 10 orders will be created, equally spaced between 1% and 5% <i>above</i> current market price (for short orders).</li></ul</td>
>    </tr>
>   <tr>
>     <td>post</td>
>     <td>No</td>
>     <td>If post=true, the order(s) will be submitted to the exchange as "Post Only" orders</td>
>   </tr>
>   <tr>
>     <td>ioc</td>
>     <td>No</td>
>     <td>If ioc=true, the order(s) will be submitted to the exchange as "Immediate or Cancel", also known as "Fill or Kill"</td>
>   </tr>
> </table>

**Important Notes Regarding Long and Short Orders**
* The sizing that you provide to the command is the total size that you would like to be long or short, once the orders have all executed. For example, if you are already long $2000, and you enter a long command with a size or $5000, then the command will issue a buy order for $3000, so that you will be long the $5000 you requested.
* If you are already long or short more than than the requested size, no orders will be executed.
* When using relative negative sizing (beginning with a -) do decrease your position size, if the resulting target size is less than zero, your position will be closed. The position will not flip between long and short in this scenario.
* If you are long and you execute a short command, only then will your position will be flipped so that you are short the requested size, and vice versa for flips from short to long. For example, if you are long $2000, and you enter a short command with a size of $5000, then a sell order of $7000 will be executed so that you are flipped short and the resulting position size equals the requested size of $5000. 


#### <a name="trade_buysell"></a>Buy and Sell Commands
The parameters for Buy and Sell commands are identical. The only difference is that, if you would like your orders to be limit orders, the price needs to be below market price for buy orders and above market price for sell orders. This affects the relative price parameters. For buy orders you want the relative prices to start with "-" (below market price) and for sell orders you want the relative prices to start with "+" (abve market price).
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=12 valign="top" align="center">trade:buy <i>or</i> trade:sell</td>
>     <td rowspan=12 valign="top">Execute a buy or sell orders using the order size provided.</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:buy</i> or <i>trade:&lt;stub&gt;:sell</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td>base</td>
>     <td rowspan=5>One of<br />these is<br />required</td>
>     <td>Order size provided in the market's <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in ETH</td>
>   </tr>
>   <tr>
>     <td>quote</td>
>     <td>Order size provided in the market's <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in BTC</td>
>   </tr>
>   <tr>
>     <td>usd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in USD. Frostybot will automatically use the BTC/USD or ETH/USD market information to calculate the order sizes.</td>
>   </tr>
>   <tr>
>     <td>size</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the order size will be $500</li><li><b>Factored Sizing:</b> If size=2x, then the order size will be calculated at double the current account balance.</li><li><b>Percentage Sizing:</b> If size=150%, then the order size will be calculated at 1.5 times the current account balance.</li></ul></td>
>   </tr>
>   <tr>
>     <td>scale</td>
>     <td>When provided, the current position size will be scaled by this value. For example, if scale=1.1, then the current position will be increased by 10%. If scale=0.9 then the current position size will be decreased by 10%.</td>
>   </tr>
>   <tr>
>     <td>maxsize</td>
>     <td>Recommended</td>
>     <td>This parameter limits the maximum size that your position is allowed to grow to. This is especially useful when using pyramiding, to ensure that you do not accidentally go beyond your acceptable risk level.</td>
>   </tr>
>   <tr>
>     <td>price</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If price=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If price=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH <i>below</i> the current market price (for buy orders). If the price=+0.5 then the price will be 0.5 ETH <i>above</i> the current market price (for sell orders).</li><li><b>Relative Percentage:</b> If price=-1%, then the price will be calculated at 1% <i>below</i> the current market price (for buy orders). If price=+1%, then the price will be calculated at 1% <i>above</i> the current market price (for sell orders).</li></ul</td>
>    </tr>
>   <tr>
>     <td>post</td>
>     <td>No</td>
>     <td>If post=true, the order will be submitted to the exchange as "Post Only" orders</td>
>   </tr>
>   <tr>
>     <td>ioc</td>
>     <td>No</td>
>     <td>If ioc=true, the order will be submitted to the exchange as "Immediate or Cancel", also known as "Fill or Kill"</td>
>   </tr>
> </table>

**Important Notes Regarding Buy and Sell Orders**
* The sizing that you provide to the command is the size of the order, and not the size of the resulting position (as with Long and Short orders). For example, if you are already long $2000, and you enter a buy command with a size or $5000, then the command will issue a buy order for $5000, so that you will end up being long $7000.
* If you are long $5000 and you enter a sell command for $2000, you will end up being long $3000.
* Unlike long and short orders, if the position size decreases below zero, the position will be flipped between long and short. For example, if you are long $2000 and you enter a sell order for $5000, then the position will flip short and you will end up being short $3000.

#### <a name="trade_close"></a>Close Orders
Close orders are used to reduce your position size or close it entirely.
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=9 valign="top" align="center">trade:close</td>
>     <td rowspan=9 valign="top">Reduce position size or close it entirely.</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:close</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td>base</td>
>     <td rowspan=4>If none of these is provided, the entire position will be closed</td>
>     <td>Order size provided in the market's <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in ETH</td>
>   </tr>
>   <tr>
>     <td>quote</td>
>     <td>Order size provided in the market's <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in BTC</td>
>   </tr>
>   <tr>
>     <td>usd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in USD. Frostybot will automatically use the BTC/USD or ETH/USD market information to calculate the order sizes.</td>
>   </tr>
>   <tr>
>     <td>size</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the current position will be reduced by $500</li><li><b>Percentage Sizing:</b> If size=15%, then the currennt position size will be reduced by 15%. If size=100% then the current position will be closed entirely.</li></ul></td>
>   </tr>
>   <tr>
>     <td>price</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If price=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If price=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH <i>below</i> the current market price. If the price=+0.5 then the price will be 0.5 ETH <i>above</i> the current market price.</li><li><b>Relative Percentage:</b> If price=-1%, then the price will be calculated at 1% <i>below</i> the current market price. If price=+1%, then the price will be calculated at 1% <i>above</i> the current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>reduce</td>
>     <td>No</td>
>     <td>If reduce=true, the order will be submitted to the exchange as "Reduce Only"</td>
>   </tr>
> </table>
**Important Notes Regarding Close Orders**
* A close order automatically takes the opposite side to your existing position. If you are long, a close order will be a sell order. If you are short, a close order will be a buy order.
* If you attempt a close order that is larger than your current position size, the position will be closed. The position will not flip between long and short.

#### <a name="trade_sltp"></a>Stop Loss and Take Profit Orders
Stop loss and take profit orders can be made on their own if you already have an open position, or they can be used as part of a long or short order (OCO orders). When combining these parameters with a long or short order, the command is not required, only the trigger prices are required. 
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=10 valign="top" align="center">trade:stoploss</td>
>     <td rowspan=10 valign="top">Create a stop loss order</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:stoploss</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td>stopbase</td>
>     <td rowspan=4>If none of these is provided, the current position size will be used</td>
>     <td>Order size provided in the market's <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in ETH</td>
>   </tr>
>   <tr>
>     <td>stopquote</td>
>     <td>Order size provided in the market's <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in BTC</td>
>   </tr>
>   <tr>
>     <td>stopusd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in USD. Frostybot will automatically use the BTC/USD or ETH/USD market information to calculate the order sizes.</td>
>   </tr>
>   <tr>
>     <td>stopsize</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the current position will be reduced by $500</li><li><b>Percentage Sizing:</b> If size=15%, then the currennt position size will be reduced by 15%. If size=100% then the current position will be closed entirely.</li></ul></td>
>   </tr>
>   <tr>
>     <td><b>stoptrigger</b></td>
>     <td>Yes</td>
>     <td>The price at which you would like the order to trigger. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If stoptrigger=8000, and the symbol is BTC/USD, then the order will be triggered at $8000</li><li><b>Relative Value</b>: If stoptrigger=-0.5 and symbol=BTC/ETH, then the trigger will be 0.5 ETH <i>below</i> the current market price. If the price=+0.5 then the trigger will be 0.5 ETH <i>above</i> the current market price.</li><li><b>Relative Percentage:</b> If stoptrigger=-1%, then the trigger will be calculated at 1% <i>below</i> the current market price. If stoptrigger=+1%, then the trigger will be calculated at 1% <i>above</i> the current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>stopprice</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If stopprice=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If stopprice=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH <i>below</i> the current market price. If the stopprice=+0.5 then the price will be 0.5 ETH <i>above</i> the current market price.</li><li><b>Relative Percentage:</b> If stopprice=-1%, then the price will be calculated at 1% <i>below</i> the current market price. If stopprice=+1%, then the price will be calculated at 1% <i>above</i> the current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>reduce</td>
>     <td>No</td>
>     <td>If reduce=true, the order will be submitted to the exchange as "Reduce Only"</td>
>   </tr>
>   <tr>
>     <td rowspan=10 valign="top" align="center">trade:takeprofit</td>
>     <td rowspan=10 valign="top">Create a take profit order</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:takeprofit</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td>profitbase</td>
>     <td rowspan=4>If none of these is provided, the current position size will be used</td>
>     <td>Order size provided in the market's <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in ETH</td>
>   </tr>
>   <tr>
>     <td>profitquote</td>
>     <td>Order size provided in the market's <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in BTC</td>
>   </tr>
>   <tr>
>     <td>profitusd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the order size, measured in USD. Frostybot will automatically use the BTC/USD or ETH/USD market information to calculate the order sizes.</td>
>   </tr>
>   <tr>
>     <td>profitsize</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the current position will be reduced by $500</li><li><b>Percentage Sizing:</b> If size=15%, then the currennt position size will be reduced by 15%. If size=100% then the current position will be closed entirely.</li></ul></td>
>   </tr>
>   <tr>
>     <td><b>profittrigger</b></td>
>     <td>Yes</td>
>     <td>The price at which you would like the order to trigger. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If profittrigger=8000, and the symbol is BTC/USD, then the order will be triggered at $8000</li><li><b>Relative Value</b>: If profittrigger=-0.5 and symbol=BTC/ETH, then the trigger will be 0.5 ETH <i>below</i> the current market price. If the price=+0.5 then the trigger will be 0.5 ETH <i>above</i> the current market price.</li><li><b>Relative Percentage:</b> If profittrigger=-1%, then the trigger will be calculated at 1% <i>below</i> the current market price. If profittrigger=+1%, then the trigger will be calculated at 1% <i>above</i> the current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>profitprice</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, the profittrigger price will be used.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If profitprice=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If profitprice=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH <i>below</i> the current market price. If the profitprice=+0.5 then the price will be 0.5 ETH <i>above</i> the current market price.</li><li><b>Relative Percentage:</b> If stopprice=-1%, then the price will be calculated at 1% <i>below</i> the current market price. If profitprice=+1%, then the price will be calculated at 1% <i>above</i> the current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>reduce</td>
>     <td>No</td>
>     <td>If reduce=true, the order will be submitted to the exchange as "Reduce Only"</td>
>   </tr>
> </table>

#### <a name="trade_ts"></a>Trailing Stop Orders (FTX Only)
Trailing stop orders are currently only supported on FTX. You can only place a trailing stop order is you currently have an open position. Trailing stop orders cannot be included as part of a long or short order as with stop loss and take profit orders.
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=5 valign="top" align="center">trade:trailstop</td>
>     <td rowspan=5 valign="top">Create a trailing stop order.</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:trailstop</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol you want to trade</td>
>   </tr>
>   <tr>
>     <td><b>trailstop</b></td>
>     <td>Yes</td>
>     <td>The distance you would like the trailing stop to trail the current market price. Can be provided in relative absolute or relative percentage forms:<br /><ul><li><b>Relative Absolute: </b>If trailstop=-50 then the trailing stop will trail at 50 below the current price (for trailing stop on long positions). If trailstop=+50 then the trailing stop will trail at 50 above the current price (for trailing stop on short positions).</li><li><b>Relative Percentage: </b>If trailstop=-5% then the trailing stop will trail at 5% below the current price (for trailing stop on long positions). If trailstop=+5% then the trailing stop will trail at 5% above the current price (for trailing stop on short positions).</li></ul></td>
>   </tr>
>   <tr>
>     <td>reduce</td>
>     <td>No</td>
>     <td>If reduce=true, the order will be submitted to the exchange as "Reduce Only"</td>
>   </tr>
> </table>

#### <a name="trade_cancel"></a>Cancelling Orders
The cancel command is used for cancelling a specific order ID. A cancelall command is used for cancelling all open orders for a specific symbol.
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=4 valign="top" align="center">trade:cancel</td>
>     <td rowspan=4 valign="top">Cancel a specific order ID</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:cancel</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for the order you want to cancel</td>
>   </tr>
>   <tr>
>     <td><b>id</b></td>
>     <td>Yes</td>
>     <td>The order ID of the order you would like to cancel.</li></ul></td>
>   </tr>
>   <tr>
>     <td rowspan=3 valign="top" align="center">trade:cancelall</td>
>     <td rowspan=3 valign="top">Cancel all open orders for a symbol</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:cancelall</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for the orders you want to cancel</td>
>   </tr>
> </table>

#### <a name="trade_leverage"></a>Margin Type and Leverage (Binance Futures Only)
The leverage command can be used to set the margin type and initial leverage for positions on a specific symbol. This command is only supported on Binance Futures.
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=5 valign="top" align="center">trade:leverage</td>
>     <td rowspan=5 valign="top">Set margin type and initial leverage</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:leverage</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for which you wish to set the margin type and leverage</td>
>   </tr>
>   <tr>
>     <td><b>type</b></td>
>     <td>Yes</td>
>     <td>The margin type you would like to use (cross or isolated)</td>
>   </tr>
>   <tr>
>     <td><b>leverage</b></td>
>     <td>No (Default 20x)</td>
>     <td>The initial leverage you would like to use for positions on this symbol (1-125)</td>
>   </tr>
> </table>

### <a name="cache"></a>Cache Management
Generally speaking, the cache will manage itself. Only use these commands when you wish to troubleshoot an issue.
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td align="center">cache:flush</td>
>     <td>Flush the cache</td>
>     <td><b>days</b></td>
>     <td>No</td>
>     <td>The amount of days of cache information you wish to keep. If not provided the entire cache will be cleared.</td>
>   </tr>
>   <tr>
>     <td align="center">cache:stats</td>
>     <td>Get the current cache stats</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>   </tr>
> </table>

### <a name="whitelist"></a>Whitelist

These commands in the <i>whitelist</i> module are used for managing the IP access control in Frostybot

> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=3>whitelist:add</td>
>     <td rowspan=3>Add a new IP address to the whitelist</td>
>    </tr>
>    <tr>
>     <td><b>ip<b/></td>
>     <td>Yes</td>
>     <td>The IP adress to add to the whitelist</td>
>    </tr>
>    <tr>
>     <td>description</td>
>     <td>No</td>
>     <td>An optional description for the whitelist entry</td>
>    </tr>
>   <tr>
>     <td rowspan=2>whitelist:get</td>
>     <td rowspan=2>Retrieve one or all of the entries in the whitelist</td>
>    </tr>
>    <tr>
>     <td>ip</td>
>     <td>No</td>
>     <td>An optional parameter to use if you would like to retrieve the whitelist entry for a specific IP adddress.</td>
>    </tr>
>   <tr>
>     <td>whitelist:delete</td>
>     <td>Delete an IP address from the whitelist</td>
>     <td><b>ip<b/></td>
>     <td>Yes</td>
>     <td>The IP adress to delete from the whitelist. Note: Some addresses cannot be deleted, such as the localhost address and the TradingView webhook addresses.</td>
>    </tr>
>   <tr>
>     <td>whitelist:enable</td>
>     <td>Globally enable whitelist verification</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>    </tr>
>   <tr>
>     <td>whitelist:disable</td>
>     <td>Globally disable whitelist verification (Not recommended)</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>     <td>&nbsp;</td>
>    </tr>
> </table>

### <a name="symbolmap"></a>Symbol Mappings

These commands in the <i>symbolmap</i> module are used for managing custom mappings to exchange symbols. For example, you could map BTCPERPETUAL to BTC-PERP on FTX and then use BTCPERPETUAL in future commands. A special symbol mapping called <i>default</i> can be used to map commands to an exchange symbol when the symbol command is not used.

> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=4>symbolmap:add</td>
>     <td rowspan=4>Add a symbol mapping for an exchange</td>
>    </tr>
>    <tr>
>     <td><b>exchange<b/></td>
>     <td>Yes</td>
>     <td>The exchange you would like to use the symbol mapping on, for example ftx.</td>
>    </tr>
>    <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The custom symbol you would like to map. If you set this to <i>default</i> then this mapping will be used for all future commands if you do not include the symbol parameter.</td>
>    </tr>
>    <tr>
>     <td><b>mapping</b></td>
>     <td>Yes</td>
>     <td>The exchange symbol you would like to map you custom symbol to</td>
>    </tr>
>   <tr>
>     <td rowspan=3>symbolmap:get</td>
>     <td rowspan=3>Get the symbol mappings for an exchange</td>
>    </tr>
>    <tr>
>     <td><b>exchange<b/></td>
>     <td>Yes</td>
>     <td>The exchange you would like to use the symbol mapping on, for example ftx, bitmex, deribit or binance.</td>
>    </tr>
>    <tr>
>     <td>symbol</td>
>     <td>No</td>
>     <td>An optional paramter to use if you would like to retrieve the symbol mapping for a specific existing custom symbol</td>
>    </tr>
>   <tr>
>     <td rowspan=3>symbolmap:delete</td>
>     <td rowspan=3>Delete a symbol mapping for an exchange</td>
>    </tr>
>    <tr>
>     <td><b>exchange<b/></td>
>     <td>Yes</td>
>     <td>The exchange for which you would like to delete a symbol mapping, for example ftx.</td>
>    </tr>
>    <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The custom symbol mapping you would like to delete.</td>
>    </tr>
> </table>

### <a name="notifications"></a>Notifications

Notifications are currently not supported. This feature will be added soon.

---


