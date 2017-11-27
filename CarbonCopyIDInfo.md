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

* [CarbonCopyID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#carboncopyid) - **Integer**: The value assigned to a specific Carbon Copy entry.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID of the Network owning the Carbon Copy.
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The MailboxID assigned to a Mailbox owning the Carbon Copy.
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: The date/time (UTC) the record was created.
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The date/time (UTC) the record was last modified.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum Status**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status): A numeric value representing the entry's status.
* [OriginalFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalfrom) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object matching the Original interchange Sender.
* [OriginalTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#originalto) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object matching the Original interchange Receiver. 
* [CCFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccfrom) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object matching the Carbon Copy interchange Sender.
* [CCTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ccto) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object matching the Carbon Copy interchange Receiver.
* [TransactionSet](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#transactionset) - **String**: String to match the Transaction Set type, standard dependant. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)