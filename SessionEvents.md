[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
 public partial class SessionEvents {
        public APICall APICall {get;set;}
        public DateTime Date {get;set;}
        public int Milliseconds {get;set;}
        public string ip {get;set;}
        public RetCode ReturnCode {get;set;}
        public string Comment {get;set;}
    }
```

***
## Public Properties

* [APICall](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#apicall) - [**Enum APICall**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#apicall):  A numeric value to represent the API Call for session event. 
* [Date](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#date) - **DateTime**: The DateTime for the session event.
* [Milliseconds](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#milliseconds) - **Integer**: The execution time for the call.
* [ip](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ip) - **String**: The Internet Protocol (IP) address for this session event.  
* [ReturnCode](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#returncode) - [**Enum RetCode**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#retcode):  A numeric value to indicate the return code result for the call. 
* [Comment](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#comment) - **String**:  Related comments logged in the system. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)