[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class ECGridIDInfo {
        public int ECGridID {get;set;}
        public int NetworkID {get;set;}
        public string NetworkName {get;set;}
        public int MailboxID {get;set;}
        public string MailboxName {get;set;}
        public string Qualifier {get;set;}
        public string ID {get;set;}
        public string Description {get;set;}
        public string DataEMail {get;set;}
        public bool MailboxDefault {get;set;}
        public StatusECGridID Status {get;set;}
        public UseType UseType {get;set;}
        public UserIDInfo Owner {get;set;}
        public ECGridOwnerInfo OwnerInfo {get;set;}
    }
```

***
## Public Properties

* [ECGridID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ecgridid) - **Integer**: A value representing a routeable address on ECGrid.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The Network where this address is located.
* [NetworkName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkname) - **String**: The name of the Network.
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The Mailbox where this address is routed on ECGrid.
* [MailboxName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxname) - **String**: The descriptive name of the Mailbox.
* [Qualifier](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#qualifier) - **String**: The X12 or EDIFACT ID Qualifier for the ISA and UNB segments.
* [ID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#id) - **String**: The X12 or EDIFACT ID for the ISA and UNB segments. 
* [Description](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#description) - **String**: The name associated with a Qualifier/ID pair. 
* [DataEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#dataemail) - **String**: When the data is to be forwarded to an SMTP or X.400 system, the e-mail address is entered here. X.400 addresses are noted by using "X400:" to prefix the address as in "X400:c=us;a=ecgrid;p=testdata;"
* [MailboxDefault](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxdefault) - **Boolean**: Indicator if this is the default mailbox.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum StatusECGridID**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statusecgridid): A numeric value representing the entry's status.
* [UseType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#usetype) - [**Enum UseType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#usetype):  A numeric value representing the entry's type of use.
* [Owner](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#owner) -[**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object to represent entry's owner. 
* [OwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ownerinfo) - [**Object ECGridOwnerInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridOwnerInfo): The OwnerInfo object is only returned if the current UserID has sufficient ownership rights to this entry; otherwise, a value of Nothing is returned for this object. Network-level users can see this information for any ECGridID in any Mailbox on the Network. Mailbox-level users only see this information within their own mailbox. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)