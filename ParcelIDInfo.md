[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class ParcelIDInfo {
        public long ParcelID {get;set;}
        public int ParcelBytes {get;set;}
        public DateTime ParcelDate {get;set;}
        public int ActualBytes {get;set;}
        public int NetworkIDFrom {get;set;}
        public string NetworkNameFrom {get;set;}
        public int MailboxIDFrom {get;set;}
        public string MailboxNameFrom {get;set;}
        public int NetworkIDTo {get;set;}
        public string NetworkNameTo {get;set;}
        public int MailboxIDTo {get;set;}
        public string MailboxNameTo {get;set;}
        public string FileName {get;set;}
        public string MailbagControlID {get;set;}
        public DateTime StatusDate {get;set;}
        public string StatusCode {get;set;}
        public string StatusMessage {get;set;}
        public short LocalStatus {get;set;}
        public DateTime LocalStatusDate {get;set;}
        public ParcelValid Valid {get;set;}
        public string Acknowledgment {get;set;}
        public Direction Direction {get;set;}
        public InterchangeIDInfo[] Interchanges {get;set;}
        public ManifestInfo[] Log {get;set;}
    }
```

***
## Public Properties

* [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelid) - **Long**: The value assigned to track a specific Parcel on ECGrid.
* [ParcelBytes](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelbytes) - **Integer**: The total number of bytes in the Parcel. This includes all interchanges and any X12.56 mailbag segments if present in the Parcel.
* [ParcelDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parceldate) - **DateTime**: The date/time the Parcel was uploaded or created on ECGrid (UTC).
* [ActualBytes](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#actualbytes) - **Integer**: The number of actual bytes. 
* [NetworkIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkidfrom) - **Integer**: The NetworkID where the Parcel originated.
* [NetworkNameFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networknamefrom) - **String**: The descriptive name of the Network.
* [MailboxIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxidfrom) - **Integer**: The MailboxID where theParcel originated.
* [MailboxNameFrom](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxnamefrom) - **String**: The descriptive name of the Mailbox.
* [NetworkIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkidto) - **Integer**: The Parcel destination NetworkID.
* [NetworkNameTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networknameto) - **String**: The descriptive name of the Network.
* [MailboxIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxidto) - **Integer**: The Parcel destination MailboxID.
* [MailboxNameTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxnameto) - **String**: The Parcel destination mailbox name.
* [FileName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#filename) - **String**: The file name assigned to a Parcel. It will be stored on disk with this name.
* [MailbagControlID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailbagcontrolid) - **String**: The X12.56 Mailbag Number if applied to this Parcel.
* [StatusDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusdate) - **DateTime**: The date/time this status was assigned (UTC).
* [StatusCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscode) - **String**: The current [status code](https://github.com/LorenData/ECGridOS_API/wiki/Parcel-(Mailbag)-Status-Codes) associated with this Parcel. The 'M' prefix refers to the Parcel (Mailbag). The suffix is a Short.
* [StatusMessage](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusmessage) - **String**: The description of the Status Code.
* [LocalStatus](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#localstatus) - **Short**: This is a status set by the developer to indicate local disposition of the Parcel. The default is 0. Values 0-31 are reserved for ECGridOS designated common values.
* [LocalStatusDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#localstatusdate) - **DateTime**: The date/time for the last Parcel Status on ECGrid (UTC).
* [Valid](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#valid) - [**Enum ParcelValid**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#parcelvalid): Indicating whether this Parcel was able to be processed completely.
* [Acknowledgment](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#acknowledgment) - **String**: Acknowledgment for this entity.
* [Direction](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#direction) - [**Enum Direction**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#direction): Indicating whether this Parcel was posted to an InBox or OutBox.
* [Interchanges](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchanges) - [**Array Object InterchangeIDInfo**](https://github.com/LorenData/ECGridOS_API/wiki/InterchangeIDInfo): The list of Interchanges within the Parcel.
* [Log](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#log) - [**Array Object ManifestInfo**](https://github.com/LorenData/ECGridOS_API/wiki/ManifestInfo): A ManifestInfo object collection of a parcel.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)