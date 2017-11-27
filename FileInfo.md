[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class FileInfo {
        public long ParcelID {get;set;}
        public string FileName {get;set;}
        public DateTime FileDate {get;set;}
        public int Bytes {get;set;}
        public EDIStandard Standard {get;set;}
        public byte[] Content {get;set;}
    }
```

***
## Public Properties

* [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelid) - **Long**: The value assigned to track a specific Parcel on ECGrid.
* [FileName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#filename) - **String**: The file name assigned to a Parcel. It will be stored on disk with this name.
* [FileDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#filedate) - **Datetime**: The date/time stamp of the file (UTC).
* [Bytes](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#bytes) - **Integer**: The number of bytes in the Parcel.
* [Standard](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#standard) - [**Enum EDIStandard**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#edistandard):  A numeric value representing the entry's EDI Standard. 
* [Content](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#content) - **Byte Array**: A byte array representing the data in the Parcel. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)