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
* [Managed](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#managed) - **Boolean**: 
* [UseType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#usetype)
* [Config](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#config)
* [ECGridAccount](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ecgridaccount)
* [DefaultAS2ID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#defaultas2id)
* [OwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ownerinfo)
* [NetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#netopsinfo)

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)