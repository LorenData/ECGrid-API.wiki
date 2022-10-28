[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Change a User's Authorizaton Level.

```C#
  public boolean UserSetAuthLevel(string SessionID,
                                  int UserID,
                                  AuthLevel AuthLevel)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#userid) - Integer
  * [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#authlevel) - AuthLevel

***

## Returns

   boolean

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
            int UserID = 37235;

            bool UserResults = ECGrid.UserSetAuthLevel(SessionID, UserID, ECGridService.AuthLevel.NetOps);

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

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/UserSetAuthLevel"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UserSetAuthLevel xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <UserID>int</UserID>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
    </UserSetAuthLevel>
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
    <UserSetAuthLevelResponse xmlns="https://os.ecgrid.io/">
      <UserSetAuthLevelResult>boolean</UserSetAuthLevelResult>
    </UserSetAuthLevelResponse>
  </soap:Body>
</soap:Envelope>
```
***

## SOAP 1.2

The following is a sample SOAP 1.2 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/soap+xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <UserSetAuthLevel xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <UserID>int</UserID>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
    </UserSetAuthLevel>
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
    <UserSetAuthLevelResponse xmlns="https://os.ecgrid.io/">
      <UserSetAuthLevelResult>boolean</UserSetAuthLevelResult>
    </UserSetAuthLevelResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/UserSetAuthLevel?SessionID=string&UserID=string&AuthLevel=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="https://os.ecgrid.io/">boolean</boolean>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/UserSetAuthLevel HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&UserID=string&AuthLevel=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="https://os.ecgrid.io/">boolean</boolean>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
