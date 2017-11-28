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
* [OwnerUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#owneruserid) - **Integer**: 
* [RoutingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#routinguserid) - **Integer**: 
* [ErrorsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#errorsuserid) - **Integer**: 
* [InterconnectsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectsuserid) - **Integer**: 
* [NoticesUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#noticesuserid) - **Integer**: 
* [ReportsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#reportsuserid) - **Integer**: 
* [AccountingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#accountinguserid) - **Integer**: 
* [CustomerServiceUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#customerserviceuserid) - **Integer**: 
* [HomeWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#homewebsite) - **String**: 
* [SupportWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#supportwebsite) - **String**: 
* [LoginWebsite](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#loginwebsite) - **String**: 
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: 
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: 
* [LastLog](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastlog) - [**Object NetworkLog**](): 
* [OwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ownerinfo) - [**Object NetworkOwnerInfo**](): 
* [NetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#netopsinfo) - [**Object NetworkNetOpsInfo**](): 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)