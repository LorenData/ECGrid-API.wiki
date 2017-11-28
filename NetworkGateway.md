[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkGateway {
        public string Application {get;set;}
        public short ApplicationTimeOut {get;set;}
        public string ApplicationLogFile {get;set;}
        public short Frequency {get;set;}
        public short MinimumPolling {get;set;}
        public NetworkGatewayHandshake Handshake {get;set;}
        public NetworkGatewayCommChannel CommChannel {get;set;}
        public NetworkGatewayConnection Connection {get;set;}
    }
```

***
## Public Properties

* [Application](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#application) - **String**: The application for this gateway.  
* [ApplicationTimeOut](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#applicationtimeout) - **Short**: The application timeout in seconds for this gateway application.  
* [ApplicationLogFile](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#applicationlogfile) - **String**: The application log file location for this gateway.  
* [Frequency](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#frequency) - **Short**: The gateway frequency for accessing this gateway in seconds. 
* [MinimumPolling](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#minimumpolling) - **Short**: The minimum gateway polling for this gateway in seconds. 
* [Handshake](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#handshake) - [**Enum NetworkGatewayHandshake**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewayhandshake): A numeric value representing the network gateway handshake type.
* [CommChannel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#commchannel)) - [**Enum NetworkGatewayCommChannel**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewaycommchannel): A numeric value representing the network gateway communication channel.
* [Connection](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#connection)) - [**Enum NetworkGatewayConnection**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewayconnection): A numeric value representing the network gateway connection type.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)