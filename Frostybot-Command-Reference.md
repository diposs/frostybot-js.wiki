---

#### <a name="structure">Command Structure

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


#### <a name="accounts"></a>Account Management

#### <a name="trade"></a>Trading and Exchange Information

##### <a name="trade_info"></a>Exchange Information 

##### <a name="trade_longshort"></a>Long and Short Commands

##### <a name="trade_buysell"></a>Buy and Sell Commands

##### <a name="trade_layered"></a>Layered Orders

##### <a name="trade_close"></a>Close Orders

##### <a name="trade_sltp"></a>Stop Loss and Take Profit Orders

##### <a name="trade_ts"></a>Trailing Stop Orders (FTX Only)

##### <a name="trade_cancel"></a>Cancelling Orders




#### <a name="cache"></a>Cache Management

#### <a name="whitelist"></a>Whitelist

#### <a name="symbolmap"></a>Symbol Mappings

#### <a name="notifications"></a>Notifications




