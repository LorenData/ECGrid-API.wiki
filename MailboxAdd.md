[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Add a Mailbox to the Session Network. 

```C#
  public int MailboxAdd(string SessionID, string Name, int UserID)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [Name](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#name) - String
  * [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#userid) - Integer

***

## Returns

   The MailboxID assigned to a Mailbox within a Network on ECGrid. - Integer

***

## Remarks

Create a new Mailbox on the Session Network. To add a Mailbox to a different Network use [MailboxAddEx()](https://github.com/LorenData/ECGridOS_API/wiki/MailboxAddEx).

The current User must have at least Network User Authorization Level..

The MailboxID is a randomly generated Integer and is unique across ECGrid.

The UserID is assigned to the Owner Contact, Errors Contact, Interconnects Contact and Notices Contact.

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
            string Name = "MailboxName";
            int UserID = 999999;

            int MailBoxID = ECGrid.MailboxAdd(SessionID, Name, UserID);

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
SOAPAction: "http://ecgridos.net/MailboxAdd"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <MailboxAdd xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <Name>string</Name>
      <UserID>int</UserID>
    </MailboxAdd>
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
    <MailboxAddResponse xmlns="http://ecgridos.net/">
      <MailboxAddResult>int</MailboxAddResult>
    </MailboxAddResponse>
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
    <MailboxAdd xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <Name>string</Name>
      <UserID>int</UserID>
    </MailboxAdd>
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
    <MailboxAddResponse xmlns="http://ecgridos.net/">
      <MailboxAddResult>int</MailboxAddResult>
    </MailboxAddResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/MailboxAdd?SessionID=string&Name=string&UserID=string HTTP/1.1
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
POST /v3.2/prod/ecgridos.asmx/MailboxAdd HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&Name=string&UserID=string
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
