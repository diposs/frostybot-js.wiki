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
>     <td rowspan=7>accounts:add</td>
>     <td rowspan=7>Add a new account stub to Frostybot</td>
>    </tr>
>    <tr>
>     <td><b>stub<b/></td>
>     <td>Yes</td>
>     <td>The stub for the account. Should be short, lowercase and should not contain any spaces or special characters</td>
>    </tr>
>    <tr>
>     <td><b>exchange</b></td>
>     <td>Yes</td>
>     <td>The exchange to connect to. Can be one of <i>"ftx"</i>, <i>"deribit"</i>, <i>"binance"</i>, or <i>"bitmex"</i></td>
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

##### <a name="info_balances"></a>Account Balances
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

##### <a name="info_markets"></a>Market Information 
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

##### <a name="info_positions"></a>Open Positions 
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

##### <a name="info_orders"></a>Order Information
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

##### <a name="trade_longshort"></a>Long and Short Commands
> <table>
>   <tr>
>     <th>Command</th>
>     <th>Description</th>
>     <th>Parameter</th>
>     <th>Required</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan=11 valign="top">trade:long</td>
>     <td rowspan=11 valign="top">Create a long order</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:long</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for which you would like to enter a long position</td>
>   </tr>
>   <tr>
>     <td>base</td>
>     <td rowspan=5>One of<br />these is<br />required</td>
>     <td>Order size provided in the markets <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the amount of ETH you would like to buy</td>
>   </tr>
>   <tr>
>     <td>quote</td>
>     <td>Order size provided in the markets <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the amount of BTC worth of ETH that you would like to buy</td>
>   </tr>
>   <tr>
>     <td>usd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the amount of USD worth of ETH that you would like to buy, using BTC. Frostybot will automatically use the BTC/USD market information to calculate this.</td>
>   </tr>
>   <tr>
>     <td>size</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the order size will be $500</li><li><b>Factored Sizing:</b> If size=2x, then the order size will be calculated at double the current account balance.</li><li><b>Percentage Sizing:</b> If size=150%, then the order size will be calculated at 1.5 times the current account balance.</li><li><b>Relative Sizing:</b> If size=+200 then the size will be calculated as the $position+$200. Conversely, if size=-200 then the size will be calculated as $position-$200.</li></ul></td>
>   </tr>
>   <tr>
>     <td>scale</td>
>     <td>When provided, the current position size will be scaled by this value. For example, if scale=1.1, then the current position will be increased by 10%. If scale=0.9 then the current position size will be decreased by 10%.</td>
>   </tr>
>   <tr>
>     <td>price</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If price=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If price=-0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH below the current market price.</li><li><b>Relative Percentage:</b> If price=-1%, then the price will be calculated at 1% below the current market price.</li><li><b>Layered Absolute:</b> If price=8000,8100,5 then 5 orders will be created, equally spaced between $8000 and $8100</li><li><b>Layered Relative:</b> If price=-10,80,6 then 6 orders will be created, equally spaced between $10 and $80 below market price.</li><li><b>Layered Relative Percentage:</b> If price=-1%,5%,10 then 10 orders will be created, equally spaced between 1% and 5% below current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>post</td>
>     <td>No</td>
>     <td>If post=true, the order(s) will be submitted as "Post Only"</td>
>   </tr>
>   <tr>
>     <td>ioc</td>
>     <td>No</td>
>     <td>If ioc=true, the order(s) will be submitted as "Immediate or Cancel", also known as "Fill or Kill"</td>
>   </tr>
>   <tr>
>     <td rowspan=11 valign="top">trade:short</td>
>     <td rowspan=11 valign="top">Create a short order</td>
>   </tr>
>   <tr>
>     <td><b>stub</b></td>
>     <td>Yes</td>
>     <td>The account stub to use to connect to the exchange<br /><br /><b>Note:</b> If the stub is supplied in the command, such as <i>trade:&lt;stub&gt;:short</i>, then it is not required as a parameter</i></td>
>   </tr>
>   <tr>
>     <td><b>symbol</b></td>
>     <td>Yes</td>
>     <td>The market symbol for which you would like to enter a short position</td>
>   </tr>
>   <tr>
>     <td>base</td>
>     <td rowspan=5>One of<br />these is<br />required</td>
>     <td>Order size provided in the markets <i>base</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the amount of ETH you would like to sell</td>
>   </tr>
>   <tr>
>     <td>quote</td>
>     <td>Order size provided in the markets <i>quote</i> currency. For example, if the symbol is ETH/BTC then this parameter would be the amount of BTC worth of ETH that you would like to sell</td>
>   </tr>
>   <tr>
>     <td>usd</td>
>     <td>Order size provided in USD. For example, if the symbol is ETH/BTC then this parameter would be the amount of USD worth of ETH that you would like to sell, using BTC. Frostybot will automatically use the BTC/USD market information to calculate this.</td>
>   </tr>
>   <tr>
>     <td>size</td>
>     <td>Order size calculated in USD.<br /><ul><li><b>Absolute Size:</b> If size=500, then the order size will be $500</li><li><b>Factored Sizing:</b> If size=2x, then the order size will be calculated at double the current account balance.</li><li><b>Percentage Sizing:</b> If size=150%, then the order size will be calculated at 1.5 times the current account balance.</li><li><b>Relative Sizing:</b> If size=+200 then the size will be calculated as the $position+$200. Conversely, if size=-200 then the size will be calculated as $position-$200.</li></ul></td>
>   </tr>
>   <tr>
>     <td>scale</td>
>     <td>When provided, the current position size will be scaled by this value. For example, if scale=1.1, then the current position will be increased by 10%. If scale=0.9 then the current position size will be decreased by 10%.</td>
>   </tr>
>   <tr>
>     <td>price</td>
>     <td>No</td>
>     <td>The price at which you would like the order to execute. If not provided, a market order will be executed at the current market price.<br />Price can be provided in a number of forms:<br /><ul><li><b>Absolute Value:</b> If price=8000, and the symbol is BTC/USD, then the order will be a limit order with a price of $8000</li><li><b>Relative Value</b>: If price=+0.5 and symbol=BTC/ETH, then the price will be 0.5 ETH above the current market price.</li><li><b>Relative Percentage:</b> If price=+1%, then the price will be calculated at 1% above the current market price.</li><li><b>Layered Absolute:</b> If price=8000,8100,5 then 5 orders will be created, equally spaced between $8000 and $8100</li><li><b>Layered Relative:</b> If price=+10,80,6 then 6 orders will be created, equally spaced between $10 and $80 above market price.</li><li><b>Layered Relative Percentage:</b> If price=+1%,5%,10 then 10 orders will be created, equally spaced between 1% and 5% above current market price.</li></ul</td>
>    </tr>
>   <tr>
>     <td>post</td>
>     <td>No</td>
>     <td>If post=true, the order(s) will be submitted as "Post Only"</td>
>   </tr>
>   <tr>
>     <td>ioc</td>
>     <td>No</td>
>     <td>If ioc=true, the order(s) will be submitted as "Immediate or Cancel", also known as "Fill or Kill"</td>
>   </tr>
> </table>

##### <a name="trade_buysell"></a>Buy and Sell Commands

##### <a name="trade_layered"></a>Layered Orders

##### <a name="trade_close"></a>Close Orders

##### <a name="trade_sltp"></a>Stop Loss and Take Profit Orders

##### <a name="trade_ts"></a>Trailing Stop Orders (FTX Only)

##### <a name="trade_cancel"></a>Cancelling Orders




### <a name="cache"></a>Cache Management

### <a name="whitelist"></a>Whitelist

### <a name="symbolmap"></a>Symbol Mappings

### <a name="notifications"></a>Notifications




