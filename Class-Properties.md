[Back To Appendix Home](https://github.com/LorenData/ECGridOS_API/wiki/Appendix)

***
#### Account

   _String_

    The account for this entity.  
 
***
#### AccountingUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for Accounting. 
 
***
#### Acknowledgment

   _String(0,511)_

     Acknowledgment for this entity.
 
***
#### ActualBytes

   _Integer_

     The number of actual bytes. 
 
***
#### AdminContact

   _String(0,80)_

    The name of the Network's administrative contact. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs.  
 
***
#### AdminEMail

   _String(0,80)_

    The email address of the Network's administrative contact.  
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs.  
 
***
#### AdminPhone

   _String(0,80)_

    The phone number for the Network's administrative contact. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs.  
 
***
#### AliasMailboxID

   _Integer_

     The alias MailboxID assigned to a within a Network on ECGrid. 
 
***
#### AliasNetworkID

   _Integer_

     The alias NetworkID assigned on ECGrid. 
 
***
#### APICall

   [APICall](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#apicall)

     An ENUM to represent the API Call for session event. 
 
***
#### Application

   _String_

    The application for this entity.  
 
***
#### ApplicationLogFile

   _String_

    The application log file for this entity.  
 
***
#### ApplicationTimeOut

   _Short_

    The application timeout for this entity.  
 
***
#### ArchiveDays

   _Short_

     The number of archive days. 
 
***
#### ArchiveDaysExternal

   _Short_

     The number of external archive days. 
 
***
#### ArchiveDaysInternal

   _Short_

     The number of internal archive days. 
 
***
#### AS2ID

   _String_

     An AS2 ID used for an entity. 
 
***
#### Attachment

   [NoteAttachment](https://github.com/LorenData/ECGridOS_API/wiki/NoteAttachment)

     An attachment associated with a note. 
 
***
#### AuthLevel 

   [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#authlevel)

     An ENUM to represent the Authority Level for system access. 
 
***
#### BeginUsage

   _System.DateTime_

     If DateTime to begin or start using an entity. 
 
***
#### BillingContact

   _String_

     The name of a contact person for billing. 
 
***
#### BillingEMail

   _String_

     The email address of a contact person for billing. 
 
***
#### BillingUserID

   _Integer_

     The value assigned to a specific Billing User entity. 
 
***
#### BillingType

   _Short_

     The value assigned to a specific Billing Type for the entity. 
 
***
#### BlockSize

   _Short_

     The value assigned to the Block Size for the entity. 
 
***
#### Bytes

   _Integer_

     The number of bytes for this entity. 
 
***
#### CarbonCopyID

   _Integer_

     The value assigned to a specific Carbon Copy entity. 
 
***
#### CCFrom

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the Carbon Copy interchange Sender. 
 
***
#### CCTo

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the Carbon Copy interchange Receiver. 
 
***
#### CellCarrier 

   [CellCarrier](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#cellcarrier)

     A ENUM to indicate the cell phone carrier in order to send SMS text messages. 
 
***
#### CellPhone 

   _String(0,20)_

     A cell phone number. 
 
***
#### Certificates

   [CertificateInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/CertificateInfo)

     An array of CertificateInfo objects for the certificates of an entity. 
 
***
#### CommChannel

   [NetworkGatewayCommChannel](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewaycommchannel)

     A Network Gateway Comm Channel ENUM of an entity. 
 
***
#### Comment

   _String_

     Related comments logged in the system. 
 
***
#### CommID

   _Integer_

     The CommID assigned to a AS2 Communication within a Mailbox within a Network on ECGrid.
 
***
#### Commissioned

   _System.DateTime_

     The DateTime an entity was commissioned. 
 
***
#### Company 

   _String(0,50)_

     A company name. 
 
***
#### Completed

   _System.DateTime_

     The DateTime an entity was completed. 
 
***
#### CompressData

   _Boolean_

     If an entity requires data to be compressed or not. 
 
***
#### Config

   [MailboxConfig](https://github.com/LorenData/ECGridOS_API/wiki/MailboxConfig)

     The Mailbox configuration object. 
 
***
#### Connection

   [NetworkGatewayConnection](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewayconnection)

     A Network Gateway Connection ENUM of an entity. 
 
***
#### ContactEMail 

   _String(6,48)_

     The Email address of a contact person for the request. 
 
***
#### ContactName

   _String(3,48)_

     The name of a contact person for the request. 
 
***
#### ContactUser

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the contact user of this entity. 
 
***
#### Content

   _byte[]_

     The base 64 byte array for the entity content. 
 
***
#### ContractID

   _Integer_

     The value assigned to a specific Contract entity. 
 
***
#### Count

   _Short_

     The number of records or entities. 
 
***
#### Created

   _System.DateTime_

     The DateTime an entity was created. 
 
***
#### CustomerServiceUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for Customer Service. 
 
***
#### DataEMail 

   _String(0,511)_

     When the data is to be forwarded to an SMTP or X.400 system, the e-mail address is entered here. X.400 addresses are noted by using "X400:" to prefix the address as in "X400:c=us;a=ecgrid;p=testdata;" 
 
***
#### Date

   _System.DateTime_

     The DateTime for the session event. 
 
***
#### dbOpenMaxCycles

   _Short_

     The Database Maximum Open Cycles for this entity. 
 
***
#### dbOpenMaxSeconds

   _Short_

     The Database Maximum Open Seconds for this entity.
 
***
#### Decommissioned

   _System.DateTime_

     The DateTime an entity was decommissioned. 
 
***
#### DefaultAS2ID

   _String_

     The Default AS2 ID used for an entity. 
 
***
#### DeleteOnDownload

   _Boolean_

    A flag indicating if the parcels are to be deleted on download is enabled for this Mailbox. 
 
***
#### Description

   _String(3,35)_

     The name associated with a Qualifier/ID pair. 

     A freeform value describing the log entry. 
 
***
#### Direction 

   [Direction](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#direction)

    ENUM Indicating whether this was posted to an InBox or OutBox. 
 
***
#### DocumentType

   _String_

     The EDI document transaction try. 
 
***
#### EBCDICFilter

   _Boolean_

    A flag indicating if EBCDIC Filtering is enabled for this Mailbox. 
    Contact NetOps for more information if you require this filter. 
 
***
#### ECGridAccount

   _Boolean_

     Flag to identify if this is an ECGrid Account.
 
***
#### ECGridID

   _Integer_

     A value representing a route-able address on ECGrid.
 
***
#### ECGridIDInfoList

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An Array of ECGridIDInfo entities. 
 
***
#### ECGridOSVersion

   _String_

    The version of the current ECGridOS API. 
 
***
#### Effective

   _System.DateTime_

     The date/time (UTC) the record becomes active.
 
***
#### ElmSep 

   _Byte (0-127)_

    Allows the forced translation of the X12 Element Separator. 
    A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
 
***
#### Email

   _String(1,50)_

     A valid Email address. 
 
***
#### EncryptData

   _Boolean_

     If an entity requires data to be encrypted or not. 
 
***
#### EncryptionDomain

   _String[]_

     The Encryption Domain array for this VPN entity. 
 
***
#### EncryptionMethod

   [NetworkVPNEncryptionMethod](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkvpnencryptionmethod)

     An ENUM to represent the Encryption Method. 
 
***
#### EndUsage

   _System.DateTime_

     If DateTime to end or stop using an entity. 
 
***
#### EndTime 

   _System.DateTime_

     If DateTime when the Session ended.
 
***
#### EnvPerMB

   _Short_

     The value assigned to the MB per Environment for the entity. 
 
***
#### ErrorContact 

   _String(0,80)_

    The name of the entity receiving error messages. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs.  
 
***
#### ErrorEMail 

   _String(0,80)_

    The email address of the entity receiving error messages. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs.  
 
***
#### ErrorsUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for errors. 
 
***
#### Events

   [SessionEvents[]](https://github.com/LorenData/ECGridOS_API/wiki/SessionEvents)

     SessionEvents Object Array of this session entity. 
 
***
#### Expires

   _System.DateTime_

     The date/time (UTC) the record terminates.
 
***
#### ExternalDirectoryIn

   _String_

     The external inbound directory for this entity. 
 
***
#### ExternalDirectoryOut

   _String_

     The external outbound directory for this entity. 
 
***
#### ExternalDirectoryRoot

   _String_

     The external root directory for this entity. 
 
***
#### FileDate

   _String_

     The date of the file. 
 
***
#### FileName

   _String_

     The name of the file. 
 
***
#### FirstName

   _String(1,50)_

     A user's first name. 
 
***
#### Frequency

   _Short_

    The gateway frequency for this entity.  
 
***
#### FTPasciiFilter 

   _Boolean_

    A flag indicating if FTP ASCII Filtering is enabled for this Mailbox. 
    Contact NetOps for more information if you require this filter. 
 
***
#### FTPClient

   [NetworkFTPInfo](https://github.com/LorenData/ECGridOS_API/wiki/NetworkFTPInfo)

    The NetworkFTPInfo Client object for this entity. 
 
***
#### FTPServer

   [NetworkFTPInfo](https://github.com/LorenData/ECGridOS_API/wiki/NetworkFTPInfo)

    The NetworkFTPInfo Server object for this entity. 
 
***
#### Gateway

   [NetworkGateway](https://github.com/LorenData/ECGridOS_API/wiki/NetworkGateway)

     A Network Gateway Object to represent of this entity. 
 
***
#### Handshake

   [NetworkGatewayHandshake](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkgatewayhandshake)

     A Network Gateway Handshake ENUM of an entity. 
 
***
#### Header

   _String_

     The EDI envelope header ISA or UNB.
 
***
#### HomeWebsite

   _String_

     Uniform Resource Locator: a specific web home page or file on the internet. 
 
***
#### Hosted

   _Boolean_

     If an entity is hosted on ECGrid or not. 
 
***
#### HTTPAuthentication

   [HTTPAuthInfo](https://github.com/LorenData/ECGridOS_API/wiki/HTTPAuthInfo)

     A HTTPAuthInfo Object to represent the HTTP authorization information of an entity. 
 
***
#### ID

   _String(1,35)_

     The X12 or EDIFACT ID for the ISA and UNB segments.
 
***
#### Identifier

   _String_

     The Unique AS2 Identifier to be used for an entity.
 
***
#### InBoxPattern

   _String_

     The InBox Pattern assigned to this entity. 
 
***
#### InBoxTimeout 

   _Short_

     The number of minutes the system should wait before sending out an e-mail notice of pending Parcels to download.
 
***
#### InterchangeControlID

   _String_

     The envelope control number for this interchange entity. 
 
***
#### InterchangeDateTime

   _System.DateTime_

     The date/time for this interchange.
 
***
#### InterchangeID

   _Long_

     The value assigned to a specific Interchange entity. 
 
***
#### InterchangeIDInfoList

   [InterchangeIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/InterchangeIDInfo)

     A InterchangeIDInfo Object Collection of an entity. 
 
***
#### InterchangeProcessDate

   _System.DateTime_

     The date/time this interchange was processed.
 
***
#### Interchanges

   [InterchangeIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/InterchangeIDInfo)

     A InterchangeIDInfo Object Collection of an entity. 
 
***
#### InterchangeNoteID

   _Integer_

     The serial/ID number assigned to the specific Interchange Note.  
 
***
#### InterconnectContact 

   _String(0,48)_

    The name of the entity receiving Interconnect requests and related issues. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs. 
 
***
#### InterconnectEMail  

   _String(0,48)_

    The email address of the entity receiving Interconnect requests and related issues. 
    This is a legacy configuration and to be deprecated in the next version and replaced with UserIDs. 
 
***
#### InterconnectID

   _Integer_

     The value assigned to a specific Interconnect request. 
 
***

#### InterconnectNoteID

   _Integer_

     The serial/ID number assigned to the specific Interconnect Note.  
 
***
#### InterconnectsUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for innerconnects. 
 
***
#### InternalDirectory

   _String_

     The internal directory for this entity. 
 
***
#### InvoiceContactContact

   _String_

     The name of a contact person for an Invoice. 
 
***
#### InvoiceContactEMail

   _String_

     The email address of a contact person for an Invoice. 
 
***
#### IP

   _String_
   _String[]_

    The Internet Protocol (IP) address for this entity.  
 
***
#### LastContact 

   _System.DateTime_

     The last date/time there was activity on this Network or the channel process checked in. 
 
***
#### LastName

   _String(1,50)_

     A user's last name. 
 
***
#### LastLog

   [NetworkLog](https://github.com/LorenData/ECGridOS_API/wiki/NetworkLog)

     Latest log entry for this Network entity.
 
***
#### LastLogin 

   _System.DateTime_

     The last date/time this User logged in.
 
***
#### LastTraffic

   _System.DateTime_

     The last DateTime the an entity had traffic. 
 
***
#### LastTrafficInbound

   _System.DateTime_

     The last DateTime the an entity had inbound traffic. 
 
***
#### LastTrafficOutbound

   _System.DateTime_

     The last DateTime the an entity had outbound traffic. 
 
***
#### LegacyPassword

   _String(1,50)_

     This is a legacy configuration for a Network Password and to be deprecated.
 
***
***
#### LocalStatus

   _Short_

   This is a status set by the developer to indicate local disposition of the Parcel. The default is 0. Values 0-31 are reserved for ECGridOS designated common values. 

***
#### LocalStatusDate

   _System.DateTime_

   The date/time of the local status.

***
#### LocalTunnel

   _String_

     The local tunnel for this VPN entity. 
 
***
#### Location 

   _String(0,255)_

     The address of the Network. 
 
***
#### LockedOut 

   _Boolean_

     Whether or not the User is currently locked out. 
 
***
#### Log

   [ManifestInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/ManifestInfo)

     A ManifestInfo Object Collection of an entity. 
 
***
#### LogDate

   _System.DateTime_

   The timestamp for the log entry.

***
#### LogicalDirectory

   _String_

     The logical directory for this entity. 
 
#### LogID

   _Integer_

     The log identifier. 
 
***
#### LoginName

   _String(8,16)_

     A user's login name. 
 
***
#### LoginWebsite

   _String_

     Uniform Resource Locator: a specific web login page or file on the internet. 
 
***
#### LowPassFilter 

   _Boolean_

    A flag indicating if Low Pass Filtering is enabled for this Mailbox. 
    Contact NetOps for more information if you require this filter. 
 
***
#### MailbagControlID

   _String_

     The X12.56 Mailbag Number if applied to this Parcel. 
 
***
#### MailbagPassThrough 

   _Boolean_

    A flag indicating if ECGrid's exclusive X12.56 Mailbag Pass Through is enabled for this Mailbox. 
    Contact NetOps for more information if you require this filter. 
 
***
#### MailboxDefault

   _Boolean_

     true if this mailbox is the default, False if it is not.

***
#### MailboxID

   _Integer_

     The MailboxID assigned to a Mailbox within a Network on ECGrid. 
 
***
#### MailboxIDFrom

   _Integer_

     The MailboxID the entity is from. 
 
***
#### MailboxIDTo

   _Integer_

     The MailboxID the entity is to. 
 
***
#### MailboxName

   _String(3,40)_

     The name of the Mailbox. 
 
***
#### MailboxNameFrom

   _String(3,40)_

     The name of the Mailbox the entity is from. 
 
***
#### MailboxNameTo

   _String(3,40)_

     The name of the Mailbox the entity is to. 
 
***
#### MailTo

   _String_

     The list of e-mail addresses the note was sent to.  
 
***
#### Managed

   _Boolean_

     Flag to identify if the mailbox is managed

***
#### ManifestDate 

   _System.DateTime_

     The date/time this transaction occurred (UTC). 
 
***
#### MasterAccount

   _String_

     An MasterAccount for this entity. 
 
***
#### MaxBatch

   _Short_

     The Maximum Batches for this entity. 
 
***
#### MaxThreads

   _Short_

     The Maximum Threads for this entity. 
 
***
#### Milliseconds

   _Integer_

    The execution time for the call.  
 
***
#### MimeTypeOverride

   _String_

     The Multipurpose Internet Mail Extension to convert to in order to supersede/override the original. 
 
***
#### MinimumPolling

   _Short_

    The Gateway Minimum Polling for this entity.  
 
***
#### Modified

   _System.DateTime_

     The DateTime an entity was last modified. 
 
***
#### Name

   _String_

     An entity or object name. 
 
***
#### NetOps 

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     The ECGrid Network Operations technician assigned to the request. This is only partially implemented for v2.0 for backwards compatibility.
 
***
#### NetOpsInfo

   [MailboxNetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/MailboxNetOpsInfo)

   [NetworkNetOpsInfo](https://github.com/LorenData/ECGridOS_API/wiki/NetworkNetOpsInfo)

     A NetOpsInfo Object to of this entity. 
 
***
#### NetworkID

   _Integer_

     The NetworkID assigned to a Network on ECGrid. 
 
***
#### NetworkIDFrom

   _Integer_

     The NetworkID the entity is from. 
 
***
#### NetworkIDTo

   _Integer_

     The NetworkID the entity is to. 
 
***
#### NetworkLogStatus

   _[NetworkLogStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networklogstatus)_

     An ENUM to represent the status an Network entity. 
 
***
#### NetworkName

   _String(0,40)_

     The name of the Network. 
 
***
#### NetworkNameFrom

   _String(0,40)_

     The name of the Network the entity is from. 
 
***
#### NetworkNameTo

   _String(0,40)_

     The name of the Network the entity is to. 
 
***
#### NetworkStatus

   [NetworkStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkstatus)

     An ENUM to indicates operational status and outage condition
 
***
#### Note

   _String(0,250)_

     The text of the Note itself.
 
***
#### NoteDate

   _System.DateTime_

   The date/time the Note was posted to the system (UTC). 

***
#### NoticesUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for notices. 
 
***
#### OpenSessions 

   _Short_

     Number of current open sessions for this User.
 
***
#### OriginalFrom

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the Original interchange Sender. 
 
***
#### OriginalTo

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the Original interchange Receiver. 
 
***
#### OutBoxPattern

   _String_

     The OutBox Pattern assigned to this entity. 
 
***
#### OutBoxTimeOut

   _Short_

     The value assigned to the outbox timeout for the entity. 
 
***
#### Owner

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the owner of an entity. 
 
***
#### OwnerInfo

   [ECGridOwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridOwnerInfo)

   [NetworkOwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/NetworkOwnerInfo)

   [MailboxOwnerInfo](https://github.com/LorenData/ECGridOS_API/wiki/MailboxOwnerInfo)

     The OwnerInfo object is only returned if the current UserID has sufficient ownership rights to this entry; otherwise, a value of Nothing is returned for this object. Network-level users can see this information for any ECGridID in any Mailbox on the Network. Mailbox-level users only see this information within their own mailbox. 
 
***
#### OwnerUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for an owner. 
 
***
#### PageNumber

   _Short_

     The page number. 
 
***
#### PageSize

   _Short_

     The size of the page. 
 
***
#### ParcelBytes

   _Integer_

     The total number of bytes in the Parcel. This includes all interchanges and any X12.56 mailbag segments if present in the Parcel. 
 
***
#### ParcelDate

   _System.DateTime_

     The date/time the Parcel was uploaded or created on ECGrid (UTC). 
 
***
#### ParcelID 

   _Long_

     The value assigned to track a specific Parcel on ECGrid. 
 
***
#### ParcelIDInfoList

   [ParcelIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/ParcelIDInfo)

     An ParcelIDInfo Object array for this entity. 
 
***
#### ParcelNoteID 

   _Integer_

     The value assigned to track a specific Parcel Note. 
 
***
#### Parcels

   [ParcelIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/ParcelIDInfo)

     An ParcelIDInfo Object collection for this interchange. 
 
***
#### Password

   _String_

    The password for this entity.  
 
***
#### Phone

   _String(0,20)_

     A phone number. 
 
***
#### PostedBy

   _String_

     The name of the person or system that posted the note. 
 
***
#### PricelistID

   _Integer_

     The value assigned to a specific Pricelist entity. 
 
***
#### ProcessID

   _Integer_

     he value assigned to a specific Process entity. 
 
***
#### Qualifier

   _String(0,3)_

     The X12 or EDIFACT ID Qualifier for the ISA and UNB segments. 
 
***
#### Receipt

   [ReceiptType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#receipttype)

     An ENUM to represent the Type of Receipt to use for an entity. 
 
***
#### RecoveryQuestion 

   _String(0,16)_

     A user defined question used to restore lost password or to activate an account with too many failed logins. 
 
***
#### Reference 

   _String(0,50)_

     A user-defined reference number to attach to a Interconnect request for TP. 
 
***
#### RemoteTunnel

   _String_

     The remote tunnel for this VPN entity. 
 
***
#### ReportsUserID

   _Integer_

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the user of this entity for reports. 
 
***
#### RequestorUser

   [UserIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/UserIDInfo)

     A UserIDInfo Object to represent the requestor of this entity. 
 
***
#### ReturnCode

   [RetCode](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#retcode)

     An ENUM to indicate the return code result for the call. 
 
***
#### Routing

   [NetworkRoutingType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkroutingtype)

     An ENUM to represent the routing of an entity. 
 
***
#### RoutingGroup

   [RoutingGroup](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#routinggroup)

     An ENUM to represent the routing group an entity. 
 
***
#### RoutingUserID

   _Integer_

     A numeric value to represent the user of this entity for routing. 
 
***
#### RoutingType

   _String_

    Used for automating Interconnects. Represents the model that the Network uses to route between Trading Partners. 
      A,B - Routing based on Receiver QID only. 
      C - Routing based on Sender/Receiver QID pairs. 
      E - ECGrid manages routing. 
 
***
#### RunDir

   _String_

     The run directory for this entity. 
 
***
#### RunStatus

   [NetworkRunStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkrunstatus)

     An ENUM to represent the entry's current running status. 
 
***
#### SegTerm

   _Byte (0-127)_

    Allows forced translation of the X12 Segment Terminator. 
    A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
 
***
#### Server

   _String_

     The server assigned to this entity. 
 
***
#### SessionEventID

   _Integer_

     The session event identifier for this entity. 
 
***
#### SessionID

   _String - GUID_

     The current session's GUID in string format. 
 
***
#### SessionStatus

   _[SessionStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#sessionstatus)_

     An ENUM to represent the status a Session entity. 
 
***
#### SharedSecret

   _String_

     The Shared Secret for this VPN entity. 
 
***
#### SignData

   _Boolean_

     If an entity requires data to have a digital signature or not. 
 
***
#### SoftwareVersion

   _String_

      The Software Version for this entity. 
 
***
#### SSLClientAuthentication

   _Boolean_

     If an entity requires SSL Client Authentication or not. 
 
***
#### Standard

   [EDIStandard](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#edistandard)

     An ENUM to represent the EDI Standard of an entity. 
 
***
#### StartTime 

   _System.DateTime_

     If DateTime when the Session started.
 
***
#### Status

   [Status](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status)

     An ENUM to represent the status an entity. 
 
***
#### StatusCode

   _String_

   [Interchange Status Code](https://github.com/LorenData/ECGridOS_API/wiki/Interchange-Status-Codes) for this entity. 
   [Parcel Status Code](https://github.com/LorenData/ECGridOS_API/wiki/Parcel-(Mailbag)-Status-Codes) for this entity. 

***
#### StatusColor

   _String_

   Color representation for the status of this entity. 

***
#### StatusDate

   _System.DateTime_

     The date/time for this Status.
 
***
#### StatusECGridID

   [StatusECGridID](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statusecgridid)

     An ENUM to represent the status an ECGridID entity.
 
***
#### StatusInterconnect

   [StatusInterconnect](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statusinterconnect)

     An ENUM to represent the status an Interconnect entity.
 
***
#### StatusMessage

   _String_

   [Interchange Status Message](https://github.com/LorenData/ECGridOS_API/wiki/Interchange-Status-Codes) for this entity. 
   [Parcel Status Message](https://github.com/LorenData/ECGridOS_API/wiki/Parcel-(Mailbag)-Status-Codes) for this entity. 
 
***
#### StripDirectedEnvelope

   _Boolean_

    A flag indicating if the non EDI file/parcel envelopes add are to be stripped for this Mailbox. 
 
***
#### SubElmSep 

   _Byte (0-127)_

    Allows the forced translation of the X12 Subelement Separator. 
    A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
 
***
#### SupportURL

   _String_

     Uniform Resource Locator: a specific web support page or file on the internet. 
 
***
#### SupportWebsite

   _String_

     Uniform Resource Locator: a specific web support page or file on the internet. 
 
***
#### SuspendPendingInterchanges

   _Boolean_

     Flag to suspend the pending interchanges for and interconnect or entity. 
 
***
#### TimeOut

   _Short_

     The Time Out value. 
 
***
#### TimeZoneOffset  

   _Short_

     The number of minutes + or - the user local time is from UTC. 
 
***
#### TotalPages

   _Short_

     The the total number of pages. 
 
***
#### TotalRecords

   _Integer_

     The the total number of records. 
 
***
#### TP

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object for the requesting Trading Partner. 
 
***
#### TPFrom

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the TP interchange Sender. 
 
***
#### TPTo

   [ECGridIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/ECGridIDInfo)

     An ECGridIDInfo Object matching the TP interchange Receiver. 
 
***
#### TransactionSet

   _String(0,20)_

     String to match the Transaction Set type, standard dependent. 
 
***
#### Type

   [ManifestType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#manifesttype)

   [NetworkType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networktype)

   [NetworkLogType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networklogtype)

     An ENUM to represent the type of this entity. 
                or
     A short string code to represent the internal Network Type within ECGrid. A few examples are below.
       VAN - Value Added Network 
       SVC - Electronic Commerce Service Provider 
       NET - Special network service. 
       INT - Internal routing service. 
       MBX - Legacy direct connected mailbox. 
 
***
#### UniqueID

   _String_

     Unique ID for an interconnect. 
 
***
#### URL

   _String_

     Uniform Resource Locator: a specific web page or file on the internet. 
 
***
#### UserDomain

   _String_

     The user domain assigned to this entity. 
 
***
#### UserID

   _Integer_

     A numeric value used to represent a specific user on the system. A value of zero indicates an internally generated entry.  
 
***
#### UserName

   _String_

     The username assigned to this entity. 
 
***
#### UseType

   [UseType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#usetype)

     An ENUM to represent the type of use for an entity. 
 
***
#### Valid

   [ParcelValid](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#parcelvalid)

    ENUM Indicating whether this Parcel was able to be processed completely. 
 
***
#### Version

   _String_

     The Version of the session ECGridOS API. 
 
***
#### VirtualDirectoryIn

   _String_

     The virutal inbound directory for this entity. 
 
***
#### VirtualDirectoryOut

   _String_

     The virtual outbound directory for this entity. 
 
***
#### VPN

   [NetworkVPN](https://github.com/LorenData/ECGridOS_API/wiki/NetworkVPN)

    The VPN object for this entity. 
 
***
#### X1256

   _Boolean_

     If an entity uses X1256 or not. 
 
***

[Back To Appendix Home](https://github.com/LorenData/ECGridOS_API/wiki/Appendix)
