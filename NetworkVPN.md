[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkVPN {
        public string LocalTunnel {get;set;}
        public string RemoteTunnel {get;set;}
        public string[] EncryptionDomain {get;set;}
        public string SharedSecret {get;set;}
        public NetworkVPNEncryptionMethod EncryptionMethod {get;set;}
    }
```

***
## Public Properties

* [LocalTunnel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#localtunnel) - **String**: The local tunnel for this VPN.
* [RemoteTunnel](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#remotetunnel) - **String**: The remote tunnel for this VPN.
* [EncryptionDomain](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#encryptiondomain) - **Array String**: The Encryption Domain array for this VPN. 
* [SharedSecret](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#sharedsecret) - **String**: The Shared Secret for this VPN.
* [EncryptionMethod](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#encryptionmethod) - [**Enum NetworkVPNEncryptionMethod**](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkvpnencryptionmethod):  A numeric 
 value to represent the Encryption Method. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)