[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
 public partial class ParcelNote {
        public long ParcelID {get;set;}
        public int ParcelNoteID {get;set;}
        public long InterchangeID {get;set;}
        public DateTime NoteDate {get;set;}
        public string StatusCode {get;set;}
        public string PostedBy {get;set;}
        public int UserID {get;set;}
        public string Note {get;set;}
    }
```

***
## Public Properties

* [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelid) - **Long**: The value assigned to a specific Parcel.
* [ParcelNoteID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#parcelnoteid) - **Integer**: The serial number assigned to the specific Parcel Note.
* [InterchangeID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interchangeid) - **Long**: The serial number assigned to a referenced Interchange, can be zero (0).
* [NoteDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#notedate) - **DateTime**: The date/time the Note was posted to the system (UTC).
* [StatusCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#statuscode) - **String**: The current [status code](https://github.com/LorenData/ECGridOS_API/wiki/Parcel-(Mailbag)-Status-Codes) associated with this Parcel. The 'M' prefix refers to the Parcel (Mailbag). The suffix is a Short.
* [PostedBy](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#postedby) - **String**: The name of the person or system that posted the note.
* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**: The UserID for the user account that posted the note. If posted by the system, the UserID will equal zero (0).
* [Note](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#note) - **String**: The text of the Note itself.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)