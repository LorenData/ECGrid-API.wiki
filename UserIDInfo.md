[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class UserIDInfo {
        public int UserID {get;set;}
        public string LoginName {get;set;}
        public string RecoveryQuestion {get;set;}
        public string FirstName {get;set;}
        public string LastName {get;set;}
        public string Company {get;set;}
        public string EMail {get;set;}
        public string Phone {get;set;}
        public string CellPhone {get;set;}
        public CellCarrier CellCarrier {get;set;}
        public short TimeZoneOffset {get;set;}
        public int NetworkID {get;set;}
        public int MailboxID {get;set;}
        public AuthLevel AuthLevel {get;set;}
        public DateTime Created {get;set;}
        public DateTime Modified {get;set;}
        public DateTime LastLogin {get;set;}
        public Status Status {get;set;}
        public bool LockedOut {get;set;}
        public short OpenSessions {get;set;}
    }
```

***
## Public Properties

* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**: A numeric value used to represent a specific user on the system.
* [LoginName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#loginname) - **String**: A user's login name.
* [RecoveryQuestion](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#recoveryquestion) - **String**: A user defined question used to restore lost password or to activate an account with too many failed logins.
* [FirstName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#firstname) - **String**: A user's first name.
* [LastName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastname) - **String**: A user's last name.
* [Company](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#company) - **String**: A company name.
* [EMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#email) - **String**: A valid Email address.
* [Phone](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#phone) - **String**: A phone number.
* [CellPhone](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#cellphone) - **String**: A Cell Phone number.
* [CellCarrier](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#cellcarrier) - [**Enum CellCarrier**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#cellcarrier): A value to indicate the cell phone carrier in order to send SMS text messages.
* [TimeZoneOffset](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#timezoneoffset) - **Short**: The number of minutes + or - the user local time is from UTC.
* [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#networkid) - **Integer**: The NetworkID assigned to Network on ECGrid.
* [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailboxid) - **Integer**: The MailboxID assigned to a Mailbox within a Network on ECGrid.
* [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#authlevel) - [**Enum AuthLevel**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#authlevel): The Authority Level for system access.
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: The date/time (UTC) the record was created.
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The date/time (UTC) the record was last modified.
* [LastLogin](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lastlogin) - **DateTime**: The last date/time this User logged in.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum Status**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status): A numeric value representing the entry's status.
* [LockedOut](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lockedout) - **Boolean**: Whether or not the User is currently locked out.
* [OpenSessions](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#opensessions) - **Short**: Number of current open sessions for this User.

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)