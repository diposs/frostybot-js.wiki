---

**Create an Ubuntu Lightsail Instance on Amazon Web Services**

This page is a quick and dirty walkthrough to show you how to set up a Amazon Lightsail Ubuntu VPS for use with Frostybot.  



**Create and Amazon Lightsail Account**

> You will need to signup at [Amazon Lightsail](https://lightsail.aws.amazon.com) (it's only about $3.50 per month).  
> 
> Once you have signed up and logged in, you will see your Lightsail dashboard.
> 
> ![](https://i.imgur.com/JsTXxQ0.png)



**Create an Ubuntu Instance**

> Click on the Create Instance button to create a new instance. Under the *Pick Your Image Instance* section, select *Linux/Unix*, then select *OS Only*, and then select Ubuntu 20.04LTS, in the order as indicated on this screenshot:
> 
> ![](https://i.imgur.com/5EHSn68.png)



**Give the Server a Name**

> Give your new instance a name under the *Identify your Instance* section
> 
> ![](C:\Users\RAL105098\AppData\Roaming\marktext\images\2020-10-25-02-31-57-image.png)



**Create the Server**

> Then click the Create Instance button at the bottom to create the instance. It should take about 2 or 3 minutes to complete. While the instance is being created, its status will be Pending like in the screenshot below:
> 
> ![](https://i.imgur.com/gsl61av.png)



**Wait for Server to be Created**

> Once the instance has been created, its status will change to *Running*. You can also see the IP address assigned to the instance. In this case its 65.0.102.24. However, this IP address is *dynamic*, which means that it will change each time the server is rebooted. Dynamic addresses are not well suited for use with webhooks, so we will need to create a *static* address and link it to the server. This will ensure that the IP address will not change when the server is rebooted..
> 
> ![](https://i.imgur.com/zdt95xz.png)



**Create a Static IP Address**

> Select the *Networking* tab in your Lightsail Dashboard, and then click on the *Create Static IP* button.
> 
> ![](https://i.imgur.com/0RAzofy.png)



**Attach the Static IP to your Server**

> Attach the new static IP to your server by selecting the server from the dropdown box. Also give the static IP address a name. Then click the *Create *button to create the static IP address.
> 
> ![](https://i.imgur.com/ULfaEGB.png)



**Keep Note of Your Static IP**

> You will then be presented with your new static IP address. This IP address will not change, even if you reboot the server. You can also point a domain name such as frostybot.mydomain.com to this IP address, but that is not in the scope of this document. You will use this IP address when configuring your webhooks, so make a note of it.
> 
> ![](https://i.imgur.com/bObydjj.png)



**How to Connect to Your Lightsail Server**

When installing Frostybot, and also when you want to use the Frostybot commandline, you will need to connect to your server's console. To do this, in Lightsail, click on *Home*, then click on the *Instances* tab, and then click on the console button as circled in the screenshot below

![](https://i.imgur.com/9gqxpso.png)

The console window will open as displayed below. This is where you can enter commands to install and use Frostybot.

![](https://i.imgur.com/Jfh1CJP.png)

****

**Your Lightsail Server is now Created**

> Once you have opened the console, you can proceed to [install Frostybot]([Installing Frostybot · CryptoMF/frostybot-js Wiki · GitHub](https://github.com/CryptoMF/frostybot-js/wiki/Installing-Frostybot)). 



**Lightsail Console Tips**

> - You can copy/paste commands from this documentation directly into the console, which is quite handy when having to enter particularly long commands.
> 
> - If you would prefer to use an SSH client (such as [PuTTy](https://www.putty.org/)), instead of the web console, you will need to download and convert your AWS keys. There is a guide on how to do this [here]([Connecting to your Linux instance from Windows using PuTTY - Amazon Elastic Compute Cloud](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)).
> 
> - If you do not type anything in the console for a while, the console will automatically disconnect from the server. If this happens, simply reconnect to the console as you did previously by clicking on the console button. 
> 
> ![](https://i.imgur.com/9gqxpso.png)

---

Continue to [Installing Frostybot]([Installing Frostybot · CryptoMF/frostybot-js Wiki · GitHub](https://github.com/CryptoMF/frostybot-js/wiki/Installing-Frostybot))