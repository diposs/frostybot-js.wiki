---

#### Starting the Frostybot Server

Now that you have successfully installed Frostybot, you need to start up the Frostybot server before you can begin to use it. To start the server, use this command:

```
frostybot start
```

#### Checking the Status of the Frostybot Server

If you need to know the current status of the Frostybot server, simply issue the following command:

```
frostybot status
```

#### Stopping the Frostybot Server

Sometimes it is necessary to stop the Frostybot server (such as in preparation for an upgrade). The command to stop Frostybot is as follows:

```
frostybot stop
```

#### Starting the Frostybot Server in Foreground Debug Mode

If you are trying to track down a bug, and would like to see the live output from the server, you can start the server in foreground mode. Note that if you get disconnected from the server while in the mode, the Frostybot server will **not** continue to run in the background.

```
frostybot debug
```

#### Upgrading the Frostybot Server

If you would like to update your Frostybot server with the latest bug fixes and features, use the upgrade command like this:

```
frostybot upgrade
```

#### Enabling the GUI

If you would like to use the Web GUI to configure your API keys and other settings, you first need to enable it form the commnandline using this command:

```
frostybot gui:enable email=<your email> password=<your password>
```

You will then be able to browse to http://\<your bot IP\> and login using the email address and password you set using the command above.
![](https://camo.githubusercontent.com/a403b4f5a152ad12eb417d677a067b6559eb30e1a481564e19f916e42e6b6117/68747470733a2f2f692e696d6775722e636f6d2f6741595477514d2e706e67)


---
Continue to [Using the Command Line Interface (CLI)](https://github.com/CryptoMF/frostybot-js/wiki/Using-the-CLI)