
***

### Frostybot Server Requirements:

- A Linux server, preferably running Ubuntu 20.04 LTS. We have included a guide to get one up and running on [AWS Lightsail](https://github.com/CryptoMF/frostybot-js/wiki/AWS-Lightsail). 
   
  _**Note:** Frostybot is developed in NodeJS, and should be able to run on Windows or another distribution of Linux.  However, if you choose to do this, please note that we will not be able to provide any support._
 
- A public **static** IP address. Since Frostybot will be receiving webhooks, it is important that the IP address remains static. This is also covered in the AWS Lightsail tutorial above.

### *(Alternative)* Use Docker:
If you would prefer to use Docker, the latest Frostybot-JS can be found at **frostyio/frostybot-js:latest**

### *(Alternative)* Use Azure (Easiest Method):
If you would like to use Azure, click the Deploy to Azure button below to easily deploy the Docker container to your Azure account. This is by far the easiest way to deploy Frostybot.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FCryptoMF%2Ffrostybot-js%2Fstable%2Fdeploy-azure.json)


***
Continue to [AWS Lightsail Guide](https://github.com/CryptoMF/frostybot-js/wiki/AWS-Lightsail)