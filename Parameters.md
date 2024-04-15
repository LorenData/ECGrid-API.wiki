[Back To Appendix Home](https://github.com/LorenData/ECGridOS_API/wiki/Appendix)

[Back to ECGridOS Wiki](https://github.com/LorenData/ECGrid-API/wiki)

***

#### ADMD

   _String_

     The X400 ADMD Value.
 
***

#### AS2Identifier

   _String_

     The Unique AS2 Identifier to be used for this AS2 connection.
 
***

#### AttachmentContent

   _byte[](Base64)_

     The base 64 byte array for the attachment content.
 
***

#### AttachmentName

   _String_

     The name of an attachment or attachment filename.
 
***

#### AuthLevel

   _[AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#authlevel)_

     The Authority Level required to access this specific note. An AuthLevel of MailboxUser allows everyone to view the note. 

***

#### BeginDate

   _System.DateTime_

     The DateTime to begin the result return or search of an Inbox or Outbox.

***

#### BeginUsage

   _System.DateTime_

     The DateTime to begin using this AS2 Connection.

***

#### Bytes

   _Integer_

     The number of bytes in the uploaded/downloaded Parcel. 

***

#### CarbonCopyID

   _Integer_

     The value assigned to a specific Carbon Copy entry. 

***

#### CellCarrier

   _[CellCarrier](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#cellcarrier)_

     The cell phone carrier used expressed as an ENUM. 

***

#### CellPhone

   _String(0,20)_

     A cell phone number.  

***

#### CommonName

   _String_

     The X400 CommonName Value.
 
***

#### Company

   _String(0,50)_

     A company name.

***

#### CompressData

   _Boolean_

     If this AS2 Connection will compress the data.

***

#### ContactEMail

   _String(6,48)_

     The Email address of a contact person for the request. 

***

#### ContactName 

   _String(3,48)_

     The name of a contact person for the request. 

***

#### ContactType

   _[NetworkContactType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkcontacttype)_

     The Type of contact this entity is being use for or the type that should be notified. 

***

#### Content

   _Byte[] (Base64)_

     A byte array representing the data in a Parcel/Entity.

***

#### Country

   _String_

     The X400 Country.
 
***

#### CurrentRecoveryAnswer

   _String(0,50)_

     The current user defined answer to the RecoveryQuestion, used to restore lost password or to activate an account with too many failed logins. 

***

#### DataEMail

   _String_

     The email address associated with the Trading Partner Data

***

#### DDA

   _String_

     The X400 DDA Value.
 
***

#### Description

   _String_

     A generic variable that is used to match any type of Description of an entity/field.
     The name associated with a Qualifier/ID pair.

***

#### DocumentType

   _[EDIStandard](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#edistandard)_

     The EDI Document Type for this parcel entity. 

***

#### ECGridID

   _Integer_

     The ECGridID representing the sending Trading Partner. 

***
#### ECGridIDCCFrom

   _Integer_

     The Trading Partner a Carbon Copy is to be sent from.  See [ECGridIDs](https://github.com/LorenData/ECGridOS_API/wiki/Trading-Partners-&-ECGridIDs). 

***

#### ECGridIDCCTo

   _Integer_

     The Trading Partner a Carbon Copy is to be sent to. See [ECGridIDs](https://github.com/LorenData/ECGridOS_API/wiki/Trading-Partners-&-ECGridIDs). 

***

#### ECGridIDFrom

   _Integer_

     The ECGridID representing the sending Trading Partner. The ECGridID representing the Original Sending Trading Partner. User -1 to match any.  See [ECGridIDs](https://github.com/LorenData/ECGridOS_API/wiki/Trading-Partners-&-ECGridIDs). 

***

#### ECGridHosted

   _Boolean_

     If this AS2 Connection will be hosted on ECGrid.

***

#### ECGridIDTo

   _Integer_

     The Trading Partner a Carbon Copy is to be sent from. The ECGridID representing the Original Receiving Trading Partner. User -1 to match any. See [ECGridIDs](https://github.com/LorenData/ECGridOS_API/wiki/Trading-Partners-&-ECGridIDs). 

#### ElmSep  

   _Byte (0-127) _

     The decimal representation of an ASCII character an X12 Element Separator. The value of 0 is used to signify no translation. 

***

#### Email

   _String(0,50)_

     A valid Email address.

***

#### EMailSystem

   _[EMailSystem](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#emailsystem)_

     The Email system type used to send/receive Trading Partner Data as an ENUM.

***

#### eMailTo

   _[eMailTo](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#emailto)_

     A flag to indicate to whom a note or update should be emailed. 

***

#### EncryptData

   _Boolean_

     If this AS2 Connection will use encrypted data.

***

#### EndDate

   _System.DateTime_

     The DateTime to begin the result return or search of an Inbox or Outbox.

***

#### EndTime

   _System.DateTime_

     When the Session ended.

***

#### EndUsage

   _System.DateTime_

     The DateTime to end using this AS2 Connection.

***

#### FileName 

   _String(1,127)_

     The file name assigned to a Parcel. It will be stored on disk with this name. 

***

#### FirstName 

   _String(1,50)_

     A user's first name. 

***

#### Generation

   _String_

     The X400 Generation Value.
 
***

#### GivenName

   _String_

     The X400 GivenName Value.
 
***

#### HTTPAuthentication

   _[HTTPAuthType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#httpauthtype)_

     The type of HTTPAuthentication expressed as an Integer - Basic (2), Digest (1), None (0)

***

#### HTTPPassword

   _String_

     The password for HTTPAuthentication - if none use empty string.

***

#### HTTPUser

   _String_

     The user for HTTPAuthentication - if none use empty string.

***

#### ID

   _String(1,35)_

     The X12 or EDIFACT ID for the ISA and UNB segments.
 
***

#### InterchangeControlID

   _String_

     The interchange control ID of the envelope.

***

#### InterchangeHeader

   _String or Base64 Byte[]_

     The EDI interchange header envelope.

***

#### InterchangeID

   _Integer_

     The value assigned to a specific interchange. 

***

#### InterconnectID

   _Integer_

     The value assigned to a specific Interconnect request.

***

#### Initials

   _String_

     The X400 Initials Value.
 
***

#### LastName 

   _String(1,50)_

     A user's last name.

***

#### Length

   _Short_

     The Number of characters or positions for a string/number.

***

#### Location

   _String_

     The location associated with this network.

***

#### LoginName

   _String(8,16)_

     A user's login name. 

***

#### MaxDays

   _Short_

     The Max Number of Days returned.

***

#### MailbagControlID

   _String_

     The ECGrid MailbagControlID assigned to the ID on the specified network. 

***

#### MailboxID

   _Integer_

     The ECGrid MailboxID assigned to the ID on the specified network. 

***

#### Managed 

   _Boolean_

     A flag to identify if the entity/mailbox is managed or not. 

***

#### MaxRecords

   _Short_

     The maximum number of records to be returned by the API call.  

***

#### Minutes 

   _Short_

     The Number of minutes for a duration as a number.

***

#### Month

   _System.DateTime_

     The month for the report. Must be the 1st of the month such as 09/01/2017. 

***

#### MoveDateTime

   _System.DateTime_

     Specified date and time in UTC (see NowUTC) for the move. At that date and time the old ECGridID will be terminated and the new ECGridID will be activated. 

***

#### Name

   _String_

     A generic variable that is used to match any type of Name field (e.g. Network Name, FirstName, LastName, LoginName, etc.). 

***

#### NetworkID 

   _Integer_
    
    The ECGrid NetworkID assigned to the network. 

***

#### NewPassword  

   _String(8,32)_

     A "strong" password with a minimum length of 8 and maximum length of 32.  

***

#### Note 

   _String(0,250)_

     A free-form note to document the transaction. 

***

#### NotifyContact 

   _Boolean_

     Indicates whether the Contact should be notified by e-mail when this Interconnect is added to the system.  

***

#### NumPeriods

   _Short_

     The number of reporting periods to include. A positive number are peroids after the TargetTime. A negative number samples periods with the TargetTime as the last period. 

***

#### N_ID

   _String_

     The X400 N_ID Value.
 
***

#### OldPassword

   _String(8,32)_

     Must match current session password.  

***

#### OrderBy

   _[OrderBy](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#orderby)_

     A numeric value representing the way to organize the data using a numeric ENUM. 

***

#### Organization

   _String_

     The X400 Organization Value.
 
***

#### OrganizationUnit

   _String_

     The X400 Organization Unit Value.
 
***

#### OtherEMailAddress 

   _String(0,48)_

     A valid e-mail address outside of a system User address. 

***
#### OwnerUserID

   _Integer_

     The ECGrid UserID for the owner of this AS2 Connection assigned to the ID on the specified mailbox. 

***

#### PageNo

   _Short_

     The number of pages to return.

***

#### PageNumber

   _Short_

     The number of the page to return.

***

#### PageSize

   _Short_

     The number of records/size to return per page.

***

#### ParcelID

   _Long_

     The value assigned to track a specific Parcel on ECGrid. 

***

#### Password

   _String(8,32)_

     A "strong" password with a minimum length of 8 and maximum length of 32 for this entity. 

***

#### PayloadPosition

   _[EMailPayload](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#emailpayload)_

     The Email payload type for the data as an ENUM.

***

#### Period

   _[StatisticsPeriod](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statisticsperiod)_

     A numeric value representing the sampling interval. 

***

#### Phone

   _String(0,20)_

     A phone number.  

***

#### Preconfirm 

   _Boolean_

     Indicates whether the interconnect should be preconfirmed.  

***

#### PRMD

   _String_

     The X400 PRMD Value.
 
***

#### Qualifier

   _String(0,3)_

     The X12 or EDIFACT ID Qualifier for the ISA and UNB segments. 
 
***

#### ReceiptType 

   _[ReceiptType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#receipttype)_

     The type of MDN Receipt expressed as an Integer ENUM

***

#### RecordsPerPage

   _Short_

     The Number of records to return per page.

***

#### RecoveryAnswer

   _String(0,50)_

     A user defined answer to the RecoveryQuestion, used to restore lost password or to activate an account with too many failed logins. 

***

#### RecoveryQuestion

   _String(0,50)_

     A user defined question used to restore lost password or to activate an account with too many failed logins. 

***

#### Reference

   _String(0,16)_

     A user-defined reference number to attach to a Interconnect request. 

***

#### Report 

   _Short_

     A numeric value representing the requested report. 

***

#### RoutingGroup

   _[RoutingGroup](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#routinggroup)_

     The type of routing group this entity is or is used for as an ENUM.

***

#### RoutingType

   _[NetworkRoutingType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkroutingtype)_

     The type of network routing this entity is or is used for as an ENUM.

***

#### RunDir

   _String_

     The Run Directory for this Network.

***

#### SegTerm 

   _Byte (0-127) _

     The decimal representation of an ASCII character an X12 Segment Terminator. The value of 0 is used to signify no translation. 

***

#### Server

   _String_

     The Server for this Network.

***

#### SessionID

   _String - GUID_
    
    The current session's GUID in string format. This is a 32-character hexidecimal string in the format:00000000-0000-0000-0000-000000000000. This is your API Key. For Legacy Calls this is the value returned by the Login() function.
  
***   
#### ShowInactive 

   _Boolean_

     A logical flag which determines if Inactive (Suspended and Terminated) records should be included in the return set. 

***
#### SignData

   _Boolean_

     If this AS2 Connection will use a digital signature.

***

#### StartTime

   _System.DateTime_

     When the Session started.

***

#### Status

   _[NetworkStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkstatus)_

     A numeric value representing the Network status expressed as an Short ENUM. 

   _[NetworkRunStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkrunstatus)_

     A numeric value representing the Network Run status expressed as an Short ENUM. 

   _[ParcelStatus](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#parcelstatus)_

     A numeric value representing the Parcel status expressed as an Short ENUM. 

   _[Status](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#status)_

     The type of Use this AS2 connection will be used for expressed as an Integer ENUM

   _[StatusInterconnect](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#statusinterconnect)_

     A numeric value representing the Interconnect's status expressed as an Short ENUM. 

***

#### SubElmSep  

   _Byte (0-127) _

     The decimal representation of an ASCII character an X12 Subelement Separator. The value of 0 is used to signify no translation. 

***

#### Surname

   _String_

     The X400 Surname Value.
 
***

#### Subject

   _String_

     The subject or brief description of a note/attachment/entity.

***

#### TargetTime

   _System.DateTime_

     This indicates the inital or final time for the report based on whether NumPeriods is positive or negative.

***

#### Text

   _String_

     The text string content to send.

***

#### TimeOutMinutes 

   _Short_

     The Number of minutes for a duration as a timeout.

***


#### TransactionSet  

   _String(0,20)_

     String to match the Transaction Set type, standard dependant. 

***

#### TransLogOnly   

   _Boolean_

     Flag to identify if this parcel is to return log only. 

***

#### Type

   _[NetworkType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networktype)_

     The type of network this entity is or is used for as an ENUM

***

#### T_ID

   _String_

     The X400 T_ID Value.
 
***

#### T_TY

   _String_

     The X400 T_TY Value.
 
***

#### UniqueID

    _String - GUID_
    
     GUID in string format. This is a 32-character hexidecimal string in the format:00000000-0000-0000-0000-000000000000. 

#### URL

   _String_

     The URL that AS2 Connection uses to communicate/connect.

***

#### UserID

   _Integer_

     A numeric value used to represent a specific user on the system.

***

#### UseType

   _[UseType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#usetype)_

     The type of Use this entity will be used for expressed as an ENUM

***

#### WebsiteType

   _[NetworkWebsiteType](https://github.com/LorenData/ECGridOS_API/wiki/ENUMs#networkwebsitetype)_

     The type of website this entity will be used for or contains expressed as an ENUM

***

#### X_121

   _String_

     The X400 X_121 Value.
 
***

[Back To Appendix Home](https://github.com/LorenData/ECGridOS_API/wiki/Appendix)