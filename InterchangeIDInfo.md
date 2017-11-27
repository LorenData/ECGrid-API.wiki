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
* [Bytes](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#bytes) - **Integer**: The total number of bytes in the Interchange. This includes the envelope, but will not include any X12.56 mailbag segments if present in the Parcel.
* [InterchangeControlID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangecontrolid) - **Long**: For X12 and EDIFACT this will be the control number
* [InterchangeDateTime](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangedatetime) - **DateTime**: The Date/Time of an Interchange derived from the Interchange Envelope ISA or UNB segment.
* [StatusDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusdate) - **DateTime**: The date/time this status was assigned (UTC).
* [StatusCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscode) - [**String InterchangeStatusCode**](https://github.com/LorenData/ECGridOS_API/wiki/Interchange-Status-Codes): The current status code associated with this Interchange. The 'E' prefix refers to the Interchange (Envelope). The suffix is a Short.
* [StatusMessage](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusmessage) - **String**: The description of the Status Code.
* [DocumentType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#documenttype) - **String**: A listing of document type(s) in an interchange (e.g. 810, 850, INVOIC, ORDERS, etc.) 
* [Header](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#header) - **String**: The complete X12 ISA or EDIFACT UNB for the interchange.
* [TPFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tpfrom) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object for the Interchange Sender.
* [TPTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#tpto) - [**Object ECGridIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo): An ECGridIDInfo Object for the Interchange Receiver.
* [Parcels](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcels) - [**Array ParcelIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ParcelIDInfo):  An ParcelIDInfo Object collection for this interchange. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)