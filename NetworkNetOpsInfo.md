[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class NetworkNetOpsInfo {
        public int BillingUserID {get;set;}
        public string BillingContact {get;set;}
        public string BillingEMail {get;set;}
        public short BillingType {get;set;}
        public string InvoiceContact {get;set;}
        public string InvoiceEMail {get;set;}
        public string SoftwareVersion {get;set;}
        public DateTime Created {get;set;}
        public DateTime Commissioned {get;set;}
        public DateTime Decommissioned {get;set;}
        public DateTime Modified {get;set;}
        public string RunDir {get;set;}
        public string InternalDirectory {get;set;}
        public string ExternalDirectoryRoot {get;set;}
        public string ExternalDirectoryIn {get;set;}
        public string ExternalDirectoryOut {get;set;}
        public short ArchiveDays {get;set;}
        public string SupportURL {get;set;}
        public short BlockSize {get;set;}
        public short EnvPerMB {get;set;}
        public short OutBoxTimeOut {get;set;}
        public string MasterAccount {get;set;}
        public int ProcessID {get;set;}
        public string UserName {get;set;}
        public string UserDomain {get;set;}
        public string Server {get;set;}
        public int AliasNetworkID {get;set;}
        public int AliasMailboxID {get;set;}
        public string InBoxPattern {get;set;}
        public string OutBoxPattern {get;set;}
        public bool X1256 {get;set;}
        public short ArchiveDaysInternal {get;set;}
        public short ArchiveDaysExternal {get;set;}
        public short MaxBatch {get;set;}
        public short dbOpenMaxCycles {get;set;}
        public short dbOpenMaxSeconds {get;set;}
        public NetworkGateway Gateway {get;set;}
        public NetworkVPN VPN {get;set;}
        public NetworkFTPInfo FTPServer {get;set;}
        public NetworkFTPInfo FTPClient {get;set;}
    }
```

***
## Public Properties

* [BillingUserID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#billinguserid) - **Integer**: The id assigned to a specific Billing User.
* [BillingContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#billingcontact) - **String**: The name of a contact person for billing. 
* [BillingEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#billingemail) - **String**: The email address of a contact person for billing. 
* [BillingType](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#billingtype) - **Short**:  The value assigned to a specific Billing Type for the entity. 
* [InvoiceContact](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#invoicecontact) - **String**: The name of a contact person for an Invoice. 
* [InvoiceEMail](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#invoiceemail) - **String**: The email address of a contact person for an Invoice. 
* [SoftwareVersion](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#softwareversion) - **String**: The Software Version for this entry. 
* [Created](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#created) - **DateTime**: The DateTime an entry was created in UTC. 
* [Commissioned](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#commissioned) - **DateTime**: The DateTime an entry was commissioned in UTC. 
* [Decommissioned](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#decommissioned) - **DateTime**: The DateTime an entry was decommissioned in UTC. 
* [Modified](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#modified) - **DateTime**: The DateTime an entry was last modified in UTC. 
* [RunDir](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#rundir) - **String**: The run directory for this entry. 
* [InternalDirectory](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#internaldirectory) - **String**: The internal directory for this entry. 
* [ExternalDirectoryRoot](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#externaldirectoryroot) - **String**: The external root directory for this entry. 
* [ExternalDirectoryOut](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#externaldirectoryout) - **String**:  The external outbound directory for this entry. 
* [ArchiveDays](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#archivedays) - **Short**: 
* [SupportURL](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#supporturl) - **String**: 
* [BlockSize](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#blocksize) - **Short**: 
* [EnvPerMB](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#envpermb) - **Short**: 
* [OutBoxTimeOut](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#outboxtimeout) - **Short**: 
* [MasterAccount](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#masteraccount) - **String**: 
* [ProcessID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#processid) - **Integer**: 
* [UserName](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#username) - **String**: 
* [UserDomain](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#userdomain) - **String**: 
* [Server](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#server) - **String**: 
* [AliasNetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#aliasnetworkid) - **Integer**: 
* [AliasMailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#aliasmailboxid) - **Integer**: 
* [InBoxPattern](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#inboxpattern) - **String**: 
* [OutBoxPattern](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#outboxpattern) - **String**: 
* [X1256](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#x1256) - **Boolean**: 
* [ArchiveDaysInternal](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#archivedaysinternal) - **Short**: 
* [ArchiveDaysExternal](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#archivedaysexternal) - **Short**: 
* [MaxBatch](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#maxbatch) - **Short**: 
* [dbOpenMaxCycles](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#dbopenmaxcycles) - **Short**: 
* [dbOpenMaxSeconds](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#dbopenmaxseconds) - **Short**: 
* [Gateway](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#gateway) - [**Object NetworkGateway**](): 
* [VPN](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#vpn) - [**Object NetworkVPN**](): 
* [FTPServer](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ftpserver) - [**Object NetworkFTPInfo**](): 
* [FTPClient](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ftpclient) - [**Object NetworkFTPInfo**](): 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)