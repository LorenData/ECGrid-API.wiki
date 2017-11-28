[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkLog {
        public int LogID {get;set;}
        public DateTime LogDate {get;set;}
        public int UserID {get;set;}
        public NetworkLogType Type {get;set;}
        public NetworkLogStatus Status {get;set;}
        public AuthLevel AuthLevel {get;set;}
        public string Description {get;set;}
    }
```

***
## Public Properties

* [LogID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#logid) - **Integer**: The log identifier. 
* [LogDate](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#logdate) - **DateTime**: The timestamp for the log entry. 
* [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userid) - **Integer**: The UserID of the person responsible for the entry. A value of zero indicates an internally generated entry.
* [Type](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#type) - [**Enum NetworkLogType**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networklogtype): Indicates whether the entry is system or user generated.
* [Status](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#status) - [**Enum NetworkLogStatus**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networklogstatus): The action that generated this log entry.
* [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#authlevel) - [**Enum AuthLevel**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#authlevel): Minimum authorization level to view this entry.
* [Description](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#description) - **String**: A freeform value describing the log entry. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)