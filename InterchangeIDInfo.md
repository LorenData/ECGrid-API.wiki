[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class InterchangeIDInfo {
        public long InterchangeID {get;set;}
        public DateTime InterchangeProcessDate {get;set;}
        public int NetworkIDFrom {get;set;}
        public string NetworkNameFrom {get;set;}
        public int MailboxIDFrom {get;set;}
        public int NetworkIDTo {get;set;}
        public string NetworkNameTo {get;set;}
        public int MailboxIDTo {get;set;}
        public EDIStandard Standard {get;set;}
        public int Bytes {get;set;}
        public string InterchangeControlID {get;set;}
        public DateTime InterchangeDateTime {get;set;}
        public DateTime StatusDate {get;set;}
        public string StatusCode {get;set;}
        public string StatusMessage {get;set;}
        public string DocumentType {get;set;}
        public string Header {get;set;}
        public ECGridIDInfo TPFrom {get;set;}
        public ECGridIDInfo TPTo {get;set;}
        public ParcelIDInfo[] Parcels {get;set;}
    }
```

***
## Public Properties

* [InterchangeID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangeid) - **Long**: A value representing a specific Interchange within ECGrid.
* [InterchangeProcessDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangeprocessdate) - **DateTime**: The Date/Time an Interchange was processed into ECGrid. 
* [NetworkIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkidfrom) - **Integer**: The NetworkID where the Parcel originated.
* [NetworkNameFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networknamefrom) - **String**:  The name of the Network where the Parcel originated.
* [MailboxIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxidfrom) - **Integer**: The MailboxID where the Parcel originated.
* [NetworkIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkidto) - **Integer**: The Parcel destination NetworkID.
* [NetworkNameTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networknameto) - **String**: The name of the Network for the Parcel destination.
* [MailboxIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxidto) - **Integer**: The Parcel destination MailboxID.
* [Standard](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#standard) - [**Enum EDIStandard**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#edistandard): The standard used for the outside envelope: X12 (ISA) or EDIFACT (UNB).
* [Bytes](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#bytes) - **Long**:
* [InterchangeControlID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangecontrolid) - **Long**:
* [InterchangeDateTime](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangedatetime) - **Long**:
* [StatusDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusdate) - **Long**:
* [StatusCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscode) - **Long**:
* [StatusMessage](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusmessage) - **Long**:
* [DocumentType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#documenttype) - **Long**:
* [Header](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#header) - **Long**:
* [TPFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tpfrom) - **Long**:
* [TPTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tpto) - **Long**:
* [Parcels](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcels) - **Long**:

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)