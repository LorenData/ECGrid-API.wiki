[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkOwnerInfo {
        public string Type {get;set;}
        public string RoutingType {get;set;}
        public NetworkRoutingType Routing {get;set;}
        public string LegacyPassword {get;set;}
        public string InterconnectContact {get;set;}
        public string InterconnectEMail {get;set;}
        public string ErrorContact {get;set;}
        public string ErrorEMail {get;set;}
        public MailboxConfig Config {get;set;}
        public int PricelistID {get;set;}
        public int ContractID {get;set;}
    }
```

***
## Public Properties

* [Type](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#type) - **String**: A short string code to represent the internal Network Type within ECGrid.
* [RoutingType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#routingtype) - **String**: Used for automating Interconnects. Represents the model that the Network uses to route between Trading Partners. 
* [Routing](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#routing) - [**Enum NetworkRoutingType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkroutingtype):  A numeric value representing the entry's routing. 
* [LegacyPassword](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#legacypassword) - **String**:  This is a legacy configuration for a Network Password and to be deprecated.
* [InterconnectContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectcontact) - **String**: The name of the entity receiving Interconnect requests and related issues.  
* [InterconnectEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectemail) - **String**: The email address of the entity receiving Interconnect requests and related issues.  
* [ErrorContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#errorcontact) - **String**: The name of the entity receiving error messages. 
* [ErrorEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#erroremail) - **String**: The email address of the entity receiving error messages. 
* [Config](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#config) - [**Object MailboxConfig**](https://github.com/LorenData/ECGridOS_API/wiki/MailboxConfig):  The Mailbox configuration object. 
* [PricelistID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#pricelistid) - **Integer**:  The value assigned to a specific Pricelist entity. 
* [ContractID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#contractid) - **Integer**:  The value assigned to a specific Contract entity. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)