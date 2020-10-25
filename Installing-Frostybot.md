---

#### Installing Frostybot Using the Install Script

> In order to assist you with installing NodeJS and Frostybot, we have created an install script to automate the process. To use this script, connect to your server's console and run the following commands (Note: You can copy/paste the commands below directly into the console):
> 
>     curl -skL https://tinyurl.com/frostybot-js -o /tmp/install.sh  
>     sudo chmod +x /tmp/install.sh  
>     sudo /tmp/install.sh
> 
> The output of the above commands should be similar to this:
> 
> ![](https://i.imgur.com/V7UALmg.png)
> 
> For more advanced users, you can follow the install progress by opening a separate console to the server and following the install log:
> 
>     sudo tail -f /tmp/install.log

#### Installing Frostybot Manually

> If you would prefer to not use the install script, you can use the following commands to manually install Frostybot:
> 
>     sudo apt update -y
>     sudo apt install nodejs npm jq wget git sqlite3
>     sudo mkdir -p /usr/local && cd /usr/local/
>     sudo git clone https://github.com/CryptoMF/frostybot-js.git frostybot-js
>     cd /usr/local/frostybot-js
>     sudo chgrp $USER -R /usr/local/frostybot-js
>     sudo npm install --unsafe-perm
>     sudo ln -s /usr/local/frostybot-js/frostybot /usr/bin/frostybot
>     frostybot start
>     frostybot autostart

#### Using Our Docker Image

> If you would prefer not to install Frostybot at all, simply use our docker image which is built from the latest frostybot-js code. 
> *Note: this option is not supported on AWS LightSail. It is intended for more advanced users who already have a Docker server set up.*
> 
>     docker run -p 80:80 --detach --name frostybot frostyio/frostybot-js:latest
> 
> To connect to your Frostybot container, use docker exec like this:
> 
>     docker exec -it frostybot "/bin/bash"
> 
>   

***

Continue to [Managing Frostybot Server](https://github.com/CryptoMF/frostybot-js/wiki/Managing-Frostybot-Server)