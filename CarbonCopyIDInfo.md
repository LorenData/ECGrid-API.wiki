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
   The value assigned to a specific Carbon Copy entry.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - Integer
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - Integer
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - DateTime
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - DateTime
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - Enum [Status](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status)
* [OriginalFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalfrom) - Object [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) 
* [OriginalTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalto) - Object [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo) 
* [CCFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccfrom) - Object [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)
* [CCTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccto) - Object [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)
* [TransactionSet](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#transactionset) - String

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)