[Back To ECGridOS Home](https://github.com/LorenData/ECGridOS_API/wiki)

***

## HTTP Get 

ECGridOS has endpoints for all API calls using the HTTP Get method. This is typically not use very often as most API calls require you to pass an API-Key or Session ID as a parameter. Since HTTP Get calls have the parameters in the URL we do not recommend this for getting your data. However this can be a beneficial for calls that don't require parameter like the Version() call. This can be used to verify the availability of our service with very little overhead.

***

## HTTP POST

HTTP Post method calls are a common way to access our web service. They are made just like a form request from a browser using the application/x-www-form-urlencoded Content Type. Please note we do not allow multipart/form-data, files are uploaded using a byte array or base64 string. All API endpoints are accessed using HTTPS and all form data is encrypted during transport using industry standard SSL security/certificates. Accessing the ECGridOS web service allows you to customize your use of this web service only implementing the calls you need and providing the freedom to connect using any programming language you want.

***

If you are using .NET please see the example in the Code section. There are full class objects and HTTP Client examples for you to get started. The code examples provided are for reference only and intended to be used as a starting point and example of how you can build the HTTP connection yourself. Please follow your companies policies and practices for software development. Set your own values for request parameters and don't store you passwords/secrets in plain text directly in the code.

***

[Back To ECGridOS Home](https://github.com/LorenData/ECGridOS_API/wiki)
