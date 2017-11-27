[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class InterconnectIDInfo {
        public int InterconnectID {get;set;}
        public string UniqueID {get;set;}
        public DateTime Created {get;set;}
        public DateTime Modified {get;set;}
        public DateTime Completed {get;set;}
        public DateTime LastTraffic {get;set;}
        public DateTime LastTrafficInbound {get;set;}
        public DateTime LastTrafficOutbound {get;set;}
        public UserIDInfo RequestorUser {get;set;}
        public UserIDInfo ContactUser {get;set;}
        public string ContactName {get;set;}
        public string ContactEMail {get;set;}
        public StatusInterconnect Status {get;set;}
        public bool SuspendPendingInterchanges {get;set;}
        public ECGridIDInfo TP1 {get;set;}
        public string AS2ID1 {get;set;}
        public string Reference1 {get;set;}
        public ECGridIDInfo TP2 {get;set;}
        public string AS2ID2 {get;set;}
        public string Reference2 {get;set;}
        public UserIDInfo NetOps {get;set;}
    }
```

***
## Public Properties

* [InterconnectID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectid) - **Integer**: The value assigned to a specific Interconnect request.
* [UniqueID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#uniqueid) - **String**: Unique Identifier for an interconnect. 
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: The date/time (UTC) the record was created.
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The date/time (UTC) the record was last modified.
* [Completed](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#completed) - **DateTime**: The date/time (UTC) the Interconnect was completed.
* [LastTraffic](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lasttraffic) - **DateTime**: The date/time (UTC) of the last traffic between these trading partners.
* [LastTrafficInbound](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lasttrafficinbound) - **DateTime**: The date/time (UTC) of the last inbound traffic between these trading partners.
* [LastTrafficOutbound](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lasttrafficoutbound) - **DateTime**: The date/time (UTC) of the last outbound traffic between these trading partners.
* [RequestorUser](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#requestoruser) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo):  The UserIDInfo of the requestor for this interconnect.
* [ContactUser](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#contactuser) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo):  The UserIDInfo of the contact user for this interconnect.
* [ContactName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#contactname) - **String**: The name of a contact person for the request.
* [ContactEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#contactemail) - **String**: The Email address of a contact person for the request.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo):  The UserIDInfo of the contact user for this interconnect.
* [SuspendPendingInterchanges](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#suspendpendinginterchanges)
* [TP1](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tp)
* [AS2ID1](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#as2id)
* [Reference1](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#reference)
* [TP2](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tp)
* [AS2ID2](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#as2id)
* [Reference2](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#reference)
* [NetOps](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#netops)

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)