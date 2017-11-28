[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkIDInfo {
        public int NetworkID {get;set;}
        public string Name {get;set;}
        public string Location {get;set;}
        public string AdminContact {get;set;}
        public string AdminPhone {get;set;}
        public string AdminEMail {get;set;}
        public DateTime LastContact {get;set;}
        public NetworkType Type {get;set;}
        public Status Status {get;set;}
        public NetworkRunStatus RunStatus {get;set;}
        public NetworkStatus NetworkStatus {get;set;}
        public bool ECGridAccount {get;set;}
        public int OwnerUserID {get;set;}
        public int RoutingUserID {get;set;}
        public int ErrorsUserID {get;set;}
        public int InterconnectsUserID {get;set;}
        public int NoticesUserID {get;set;}
        public int ReportsUserID {get;set;}
        public int AccountingUserID {get;set;}
        public int CustomerServiceUserID {get;set;}
        public string HomeWebsite {get;set;}
        public string SupportWebsite {get;set;}
        public string LoginWebsite {get;set;}
        public DateTime Created {get;set;}
        public DateTime Modified {get;set;}
        public NetworkLog LastLog {get;set;}
        public NetworkOwnerInfo OwnerInfo {get;set;}
        public NetworkNetOpsInfo NetOpsInfo {get;set;}
    }
```

***
## Public Properties

* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID assigned to a Network on ECGrid.
* [Name](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#name) - **String**: The descriptive name of the Network.
* [Location](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#location) - **String**: The address of the Network.
* [AdminContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#admincontact) - **String**: The name of the Network's administrative contact.
* [AdminPhone](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#adminphone) - **String**: The phone number for the Network's administrative contact.
* [AdminEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#adminemail) - **String**: The email address of the Network's administrative contact.
* [LastContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastcontact) - **DateTime**: The last date/time there was activity on this Network or the channel process checked in.
* [Type](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#type) - [**Enum NetworkType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networktype): A public descriptor of the Network type, (e.g. Network, Router). A more detailed value is available to owners in the OwnerInfo subclass.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum Status**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status): A numeric value representing the entry's status.
* [RunStatus](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#runstatus) - [**Enum NetworkRunStatus**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkrunstatus): A numeric value representing the entry's current running status.
* [NetworkStatus](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkstatus) - [**Enum NetworkStatus**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkstatus): Indicates operational status and outage condition.
* [ECGridAccount](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ecgridaccount) - **Boolean**: Flag to identify if this is an ECGrid Account.
* [OwnerUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#owneruserid) - **Integer**: A UserIDInfo ID to represent the owner user of this network. 
* [RoutingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#routinguserid) - **Integer**: A UserIDInfo ID to represent the routing user of this network. 
* [ErrorsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#errorsuserid) - **Integer**: A UserIDInfo ID to represent the error user of this network. 
* [InterconnectsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectsuserid) - **Integer**: A UserIDInfo ID to represent the interconnect user of this network. 
* [NoticesUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#noticesuserid) - **Integer**: A UserIDInfo ID to represent the notice user of this network. 
* [ReportsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#reportsuserid) - **Integer**: A UserIDInfo ID to represent the report user of this network. 
* [AccountingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#accountinguserid) - **Integer**: A UserIDInfo ID to represent the accounting user of this network. 
* [CustomerServiceUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#customerserviceuserid) - **Integer**: A UserIDInfo ID to represent the customer service user of this network. 
* [HomeWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#homewebsite) - **String**: Uniform Resource Locator: a specific web home page or file on the internet for this network. 
* [SupportWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#supportwebsite) - **String**: Uniform Resource Locator: a specific web support page or file on the internet for this network. 
* [LoginWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#loginwebsite) - **String**: Uniform Resource Locator: a specific web login page or file on the internet for this network. 
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**:  The DateTime this network was created in UTC. 
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The DateTime this network was last modified in UTC. 
* [LastLog](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastlog) - [**Object NetworkLog**](https://github.com/LorenData/ECGridOS_API/wiki/NetworkLog): Latest log entry for this Network 
* [OwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ownerinfo) - [**Object NetworkOwnerInfo**](https://github.com/LorenData/ECGridOS_API/wiki/NetworkOwnerInfo): The OwnerInfo object is only returned if the current UserID has sufficient ownership rights to this entry; otherwise, a value of Nothing is returned for this object.
* [NetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#netopsinfo) - [**Object NetworkNetOpsInfo**](https://github.com/LorenData/ECGridOS_API/wiki/NetworkNetOpsInfo):  A NetOpsInfo object to of this network. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)