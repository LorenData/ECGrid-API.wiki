[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
 public partial class SessionInfo {
        public string ECGridOSVersion {get;set;}
        public string SessionID {get;set;}
        public int SessionEventID {get;set;}
        public int UserID {get;set;}
        public string LoginName {get;set;}
        public string FirstName {get;set;}
        public string LastName {get;set;}
        public string Company {get;set;}
        public string EMail {get;set;}
        public string Phone {get;set;}
        public float TimeZoneOffset {get;set;}
        public AuthLevel AuthLevel {get;set;}
        public DateTime LastLogin {get;set;}
        public short OpenSessions {get;set;}
        public short TimeOut {get;set;}
        public int NetworkID {get;set;}
        public int MailboxID {get;set;}
        public string ip {get;set;}
    }
```

***
## Public Properties

* [ECGridOSVersion](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ecgridosversion) - **String**: The version of the current ECGridOS API.
* [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#sessionid) - **String**: The current session's GUID in string format.
* [SessionEventID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#sessioneventid) - **Integer**: The session event identifier. 
* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**:A numeric value used to represent a specific user on the system.
* [LoginName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#loginname) - **String**: A user's login name.
* [FirstName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#firstname) - **String**: A user's first name.
* [LastName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastname) - **String**: A user's last name.
* [Company](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#company) - **String**: A company name.
* [EMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#email) - **String**: A valid Email address.
* [Phone](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#phone) - **String**: A phone number.
* [TimeZoneOffset](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#timezoneoffset) - **Float**: The number of minutes + or - the user local time is from UTC.
* [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#authlevel) - [**Enum AuthLevel**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#authlevel): The Authority Level for system access.
* [LastLogin](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastlogin) - **DateTime**: The last date/time this User logged in.
* [OpenSessions](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#opensessions) - **Short**: The number of current open session for this User.
* [TimeOut](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#timeout) - **Short**: The maximum number of seconds between calls in a session before it automatically times out.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID assigned to Network on ECGrid.
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The MailboxID assigned to a Mailbox within a Network on ECGrid.
* [ip](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ip) - **String**: The IP address for the current session.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)