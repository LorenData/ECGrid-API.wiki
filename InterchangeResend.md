[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***
Resend and Interchange, allows for rerouting.

```C#
public bool InterchangeResend(string SessionID, long InterchangeID)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [InterchangeID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interchangeid) - Long

***

## Returns

  True if successful, false on failure. - Boolean

***

## Remarks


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
            int InterchangeID = 976;

            bool InterchangeResent = ECGrid.InterchangeResend(SessionID, InterchangeID);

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
SOAPAction: "http://ecgridos.net/InterchangeResend"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterchangeResend xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <InterchangeID>long</InterchangeID>
    </InterchangeResend>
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
    <InterchangeResendResponse xmlns="http://ecgridos.net/">
      <InterchangeResendResult>boolean</InterchangeResendResult>
    </InterchangeResendResponse>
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
    <InterchangeResend xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <InterchangeID>long</InterchangeID>
    </InterchangeResend>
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
    <InterchangeResendResponse xmlns="http://ecgridos.net/">
      <InterchangeResendResult>boolean</InterchangeResendResult>
    </InterchangeResendResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/InterchangeResend?SessionID=string&InterchangeID=string HTTP/1.1
Host: ecgridos.net
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="http://ecgridos.net/">boolean</boolean>
```

***

## HTTP POST

The following is a sample HTTP POST request and response. The placeholders shown need to be replaced with actual values.

```HTTP
POST /v3.2/prod/ecgridos.asmx/InterchangeResend HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&InterchangeID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="http://ecgridos.net/">boolean</boolean>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
