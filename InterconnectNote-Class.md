[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class InterconnectNote {
        public int InterconnectID {get;set;}
        public int InterconnectNoteID {get;set;}
        public DateTime NoteDate {get;set;}
        public StatusInterconnect Status {get;set;}
        public string PostedBy {get;set;}
        public int UserID {get;set;}
        public string MailTo {get;set;}
        public string Note {get;set;}
        public NoteAttachment Attachment {get;set;}
    }
```

***
## Public Properties

* [InterconnectID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectid) - **Integer**: The value assigned to a specific Interconnect request.
* [InterconnectNoteID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#interconnectnoteid) - **Integer**: The serial number assigned to the specific Interconnect Note.
* [NoteDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#notedate) - ***DateTime**: The date/time the Note was posted to the system (UTC).
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum StatusInterconnect**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statusinterconnect): A numeric value representing the Interconnect's status.
* [PostedBy](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#postedby) - **String**: The name of the person or system that posted the note.
* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**: The UserID for the user account that posted the note. If posted by the system, the UserID will equal zero (0).
* [MailTo](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailto) - **String**: The list of e-mail addresses the note was sent to.
* [Note](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#note) - **String**: The text of the Note itself.
* [Attachment](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#attachment) - [**Object NoteAttachment**](https://github.com/LorenData/ECGridOS_API/wiki/NoteAttachment):  the note attachment object associated with this note. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)