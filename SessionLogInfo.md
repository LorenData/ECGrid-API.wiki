[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class SessionLogInfo {
        public string SessionID {get;set;}
        public DateTime StartTime {get;set;}
        public DateTime EndTime {get;set;}
        public DateTime Expires {get;set;}
        public int NetworkID {get;set;}
        public int MailboxID {get;set;}
        public int UserID {get;set;}
        public SessionStatus Status {get;set;}
        public string Version {get;set;}
        public SessionEvents[] Events {get;set;}
    }
```

***
## Public Properties

* [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#sessionid) - **String**: The current session's GUID in string format.
* [StartTime](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#starttime) - **DateTime**: When the Session started with a Login.
* [EndTime](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#endtime) - **DateTime**: When the Session was ended with a Logout. 
* [Expires](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#expires) - **DateTime**: When the Session will or did expire due to inactivity. 
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID assigned to Network on ECGrid.
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The MailboxID assigned to a Mailbox within a Network on ECGrid.
* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**: A numeric value used to represent a specific user on the system.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum SessionStatus**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#sessionstatus): Whether the Session is currently Open, Closed or Expired.
* [Version](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#version) - **String**:  The Version of the session ECGridOS API. 
* [Events](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#events) - [**Array Object SessionEvents**](https://github.com/LorenData/ECGridOS_API/wiki/SessionEvents): A listing off all calls made during the Session. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)