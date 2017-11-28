[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class MailboxIDInfo {
        public int MailboxID {get;set;}
        public int NetworkID {get;set;}
        public string Name {get;set;}
        public DateTime Created {get;set;}
        public DateTime Modified {get;set;}
        public Status Status {get;set;}
        public string Description {get;set;}
        public UserIDInfo OwnerUserID {get;set;}
        public UserIDInfo ErrorsUserID {get;set;}
        public UserIDInfo InterconnectsUserID {get;set;}
        public UserIDInfo NoticesUserID {get;set;}
        public UserIDInfo ReportsUserID {get;set;}
        public UserIDInfo CustomerServiceUserID {get;set;}
        public UserIDInfo AccountingUserID {get;set;}
        public bool Managed {get;set;}
        public UseType UseType {get;set;}
        public MailboxConfig Config {get;set;}
        public bool ECGridAccount {get;set;}
        public string DefaultAS2ID {get;set;}
        public MailboxOwnerInfo OwnerInfo {get;set;}
        public MailboxNetOpsInfo NetOpsInfo {get;set;}
    }
```

***
## Public Properties

* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The MailboxID assigned to this Mailbox. It is unique throughout ECGrid.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The Network where this Mailbox exists.
* [Name](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#name) - **String**: The descriptive name of the Mailbox.
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: The date/time (UTC) the record was created.
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The date/time (UTC) the record was last modified.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum Status**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status): A numeric value representing the Mailbox's current status.
* [Description](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#description) - **String**: A description for this mailbox.
* [OwnerUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#owneruserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user having ownership of this Mailbox.
* [ErrorsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#errorsuserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive error messages.
* [InterconnectsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectsuserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive Interconnect messages.
* [NoticesUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#noticesuserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive administrative ECGrid messages.
* [ReportsUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#reportsuserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive report ECGrid messages.
* [CustomerServiceUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#customerserviceuserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive customer service ECGrid messages.
* [AccountingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#accountinguserid) - [**Object UserIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo): A UserIDInfo Object for the user to receive accounting ECGrid messages.
* [Managed](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#managed) - **Boolean**: Whether or not ECGrid manages the Mailbox (default=true). 
* [UseType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#usetype) - [**Enum UseType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#usetype): A numeric value representing the Mailbox's current use type.
* [Config](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#config) - [**Object MailboxConfig**](https://github.com/LorenData/ECGridOS_API/wiki/MailboxConfig): An object representing the configuration options for this mailbox.
* [ECGridAccount](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ecgridaccount) - **Boolean**: Flag to identify if this is an ECGrid Account.
* [DefaultAS2ID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#defaultas2id) - **String**: the Default As2 Identifier for this mailbox. 
* [OwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ownerinfo) - [**Object MailboxOwnerInfo**](https://github.com/LorenData/ECGridOS_API/wiki/MailboxOwnerInfo): The OwnerInfo object is only returned if the current UserID has sufficient ownership rights to this entry; otherwise, a value of Nothing is returned for this object. Network-level users can see this information for any ECGridID in any Mailbox on the Network. Mailbox-level users only see this information within their own mailbox. 
* [NetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#netopsinfo) - [**Object MailboxNetOpsInfo**](https://github.com/LorenData/ECGridOS_API/wiki/MailboxNetOpsInfo):  A NetOpsInfo object of this mailbox. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)