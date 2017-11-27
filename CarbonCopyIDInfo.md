[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class CarbonCopyIDInfo {
        public int CarbonCopyID {get;set;}
        public int NetworkID {get;set;}      
        public int MailboxID {get;set;}       
        public DateTime Created {get;set;}    
        public DateTime Modified {get;set;}
        public Status Status {get;set;}
        public ECGridIDInfo OriginalFrom {get;set;}
        public ECGridIDInfo OriginalTo {get;set;}
        public ECGridIDInfo CCFrom {get;set;}
        public ECGridIDInfo CCTo {get;set;}
        public string TransactionSet {get;set;}
    }
```

***
## Public Properties

* [CarbonCopyID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#carboncopyid) - Integer
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - Integer
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - Integer
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - DateTime
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - DateTime
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - Status Enum
* [OriginalFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalfrom) - [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) Object
* [OriginalTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalto) - [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) Object
* [CCFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccfrom) - [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) Object
* [CCTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccto) - [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) Object
* [TransactionSet](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#transactionset) - String

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)