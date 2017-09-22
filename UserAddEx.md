[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Create a User for a specified Network/Mailbox.

```C#
 public int UserAddEx(string SessionID, 
                    int NetworkID,
                    int MailboxID, 
                    string LoginName, 
                    string Password, 
                    string RecoveryQuestion, 
                    string RecoveryAnswer, 
                    string FirstName, 
                    string LastName, 
                    string Company, 
                    string EMail, 
                    string Phone, 
                    string CellPhone, 
                    CellCarrier CellCarrier, 
                    AuthLevel AuthLevel)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [LoginName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#loginname) - String
  * [Password](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#password) - String
  * [RecoveryQuestion](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#recoveryquestion) - String
  * [RecoveryAnswer](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#recoveryanswer) - String
  * [FirstName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#firstname) - String
  * [LastName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#lastname) - String
  * [Company](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#company) - String
  * [EMail](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#email) - String
  * [Phone](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#phone) - String
  * [CellPhone](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#cellphone) - String
  * [CellCarrier](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#cellcarrier) - Short ENUM
  * [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#authlevel) - Short ENUM

***

## Returns

   UserID -  Used to represent a specific user on the system. - Integer

***

## Remarks

This will add a new user to a specified Network/Mailbox. The maximum Authorization Level is that of the current Session UserID.

***

## Code Example

C#
```C#
using System.Xml;
using System.Web.Services.Protocols;
using ECGridService = <ProjectName>.net.ecgridos;

try
{
    using (ECGridService.ECGridOSAPIv3 ECGrid = new ECGridService.ECGridOSAPIv3())
    {
        try
        {
            string SessionID = "00000000-0000-0000-0000-000000000000";
            int NetworkID = 56845;
            int MailboxID = 5684456;
            string LoginName = "UserLoginName";
            string Password = "Password";
            string RecoveryQuestion = "Question";
            string RecoveryAnswer = "Answer";
            string FirstName = "FirstName";
            string LastName = "LastName";
            string Company = "CompanyName";
            string EMail = "person@domain.com";
            string Phone = "1234567890";
            string CellPhone = "0987654321";

            int UserResults= ECGrid.UserAddEx(SessionID, NetworkID, MailboxID, LoginName, Password, RecoveryQuestion, RecoveryAnswer, FirstName, LastName, Company, EMail, Phone, CellPhone, ECGridService.CellCarrier.ATT, ECGridService.AuthLevel.NetworkAdmin);

        }
        catch (SoapException SoapEx)
        {
            // See SOAP Exceptions in the Appendix
            var ECG_Ex = CatchException(SoapEx);
            Console.WriteLine($"ECGridOS Soap Exception: {ECG_Ex.ErrorCode} , Item: {ECG_Ex.ErrorItem}, Message: {ECG_Ex.ErrorMessage}, String: {ECG_Ex.ErrorString}");
        }
    } // END USING
}
catch (Exception ex){ Console.WriteLine("Unhandled Exception: " + ex.ToString()); }
```

***

## SOAP 1.1 

The following is a sample SOAP 1.1 request and response. The placeholders shown need to be replaced with actual values.

```XML
POST /v3.2/prod/ecgridos.asmx HTTP/1.1
Host: ecgridos.net
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://ecgridos.net/UserAddEx"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UserAddEx xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <LoginName>string</LoginName>
      <Password>string</Password>
      <RecoveryQuestion>string</RecoveryQuestion>
      <RecoveryAnswer>string</RecoveryAnswer>
      <FirstName>string</FirstName>
      <LastName>string</LastName>
      <Company>string</Company>
      <EMail>string</EMail>
      <Phone>string</Phone>
      <CellPhone>string</CellPhone>
      <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
    </UserAddEx>
  </soap:Body>
</soap:Envelope>
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UserAddExResponse xmlns="http://ecgridos.net/">
      <UserAddExResult>int</UserAddExResult>
    </UserAddExResponse>
  </soap:Body>
</soap:Envelope>
```

***

## SOAP 1.2

The following is a sample SOAP 1.2 request and response. The placeholders shown need to be replaced with actual values.

```XML
POST /v3.2/prod/ecgridos.asmx HTTP/1.1
Host: ecgridos.net
Content-Type: application/soap+xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <UserAddEx xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <LoginName>string</LoginName>
      <Password>string</Password>
      <RecoveryQuestion>string</RecoveryQuestion>
      <RecoveryAnswer>string</RecoveryAnswer>
      <FirstName>string</FirstName>
      <LastName>string</LastName>
      <Company>string</Company>
      <EMail>string</EMail>
      <Phone>string</Phone>
      <CellPhone>string</CellPhone>
      <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
    </UserAddEx>
  </soap12:Body>
</soap12:Envelope>
```

```XML
HTTP/1.1 200 OK
Content-Type: application/soap+xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <UserAddExResponse xmlns="http://ecgridos.net/">
      <UserAddExResult>int</UserAddExResult>
    </UserAddExResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/UserAddEx?SessionID=string&NetworkID=string&MailboxID=string&LoginName=string&Password=string&RecoveryQuestion=string&RecoveryAnswer=string&FirstName=string&LastName=string&Company=string&EMail=string&Phone=string&CellPhone=string&CellCarrier=string&AuthLevel=string HTTP/1.1
Host: ecgridos.net
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="http://ecgridos.net/">int</int>
```

***

## HTTP POST

The following is a sample HTTP POST request and response. The placeholders shown need to be replaced with actual values.

```HTTP
POST /v3.2/prod/ecgridos.asmx/UserAddEx HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&LoginName=string&Password=string&RecoveryQuestion=string&RecoveryAnswer=string&FirstName=string&LastName=string&Company=string&EMail=string&Phone=string&CellPhone=string&CellCarrier=string&AuthLevel=string

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="http://ecgridos.net/">int</int>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
