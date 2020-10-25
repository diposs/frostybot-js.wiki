
***

#### Introduction to REST

> REST, or REpresentational State Transfer, is an architectural style for providing standards between computer systems on the web, making it easier for systems to communicate with each other. REST-compliant systems, often called RESTful systems, are characterized by how they are stateless and separate the concerns of client and server. 
> 
> REST is a commonly-used method of providing integration between different systems. It is similar in function to a webhook, except where a webhook contains only a single endpoint (like /frostybot) and HTTP method (POST), REST uses separate endpoints for each data type and various HTTP methods to perform operations on that data.
> 
> For example, using the **http://\<your static ip\>/rest/accounts** endpoint, you can perform multiple account actions in Frostybot by using different types of HTTP requests:
> 
> * **POST**: Add a new account
> * **PUT**: Update an existing account
> * **GET**: Retrieve account information
> * **DELETE**: Delete an account
>
> It is worthwhile noting that Frostybot uses REST to communicate with your exchange. It provides you with a simple webhook interface for receiving TradingView alerts and translates those incoming webhook requests into REST requests which it sends to your exchange. In this way, Frostybot is basically just a proxy of sorts.
>
> If you don't fully understand this concept, don't worry. Typically REST APIs are used by developers who understand how they work. If you are not planning on integrating with anything other than TradingView, then there is no need to understand the REST API. You can safely skip this page in the documentation. The Frostybot REST API is for developers that want different integration capabilities than what webhooks provide.

#### REST Documentation
> Since the REST API is for specific niche cases, we have not yet fully documented it, and have chosen to instead focus on the documentation of the more commonly used parts of Frostybot. 
> 
> We will get around to fully documenting the REST API on Swagger, but for the moment we have some auto-generated documentation from Postman available [here](https://documenter.getpostman.com/view/6308544/TVYF7dc3). If you need more information about the REST API, please feel free to ask us on our [Discord channels](https://discord.gg/yK4U93s).