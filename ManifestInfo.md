[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class ManifestInfo {
        public DateTime ManifestDate {get;set;}
        public int NetworkID {get;set;}
        public string NetworkName {get;set;}
        public ManifestType Type {{get;set;}
        public long ParcelID {get;set;}
        public long InterchangeID {get;set;}
        public string StatusCode {get;set;}
        public string StatusMessage {get;set;}
        public string StatusColor {get;set;}
    }
```

***
## Public Properties

* [ManifestDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#manifestdate) - **DateTime**: The date/time this transaction occurred (UTC).
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID of the system posting the Manifest transaction.
* [NetworkName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkname) - **String**: The name of the system posting the Manifest transaction.
* [Type](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#type) - [**Enum ManifestType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#manifesttype): A numeric value representing the Manifest's type.
* [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelid) - **Long**: The Parcel referenced by the Manifest.
* [InterchangeID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangeid) - **Long**: The Interchange referenced by the Manifest.
* [StatusCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscode) - **String**: The process status code associated with this Manifest. An 'M' prefix refers to the Parcel (Mailbag) and an 'E' prefer refers to the Interchange (Envelope). The suffix is a Short.[Interchange Status Code](https://github.com/LorenData/ECGridOS_API/wiki/Interchange-Status-Codes) for this entity. 
   [Parcel Status Code](https://github.com/LorenData/ECGridOS_API/wiki/Parcel-(Mailbag)-Status-Codes) for this entity. 
* [StatusMessage](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statusmessage) - **String**: The description of the Status Code.
* [StatusColor](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscolor) - **String**: Color representation for the status of this entity.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)