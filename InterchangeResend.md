[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Resend and Interchange, allows for rerouting.

```C#
  public long InterchangeResend(string SessionID,
                                long InterchangeID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [InterchangeID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interchangeid) - Long

***

## Returns

   long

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
            long InterchangeID = 976;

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

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/InterchangeResend"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterchangeResend xmlns="https://os.ecgrid.io/">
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
    <InterchangeResendResponse xmlns="https://os.ecgrid.io/">
      <InterchangeResendResult>
        <Id>long</Id>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <ECGridIDFrom>int</ECGridIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <MailboxIDTo>int</MailboxIDTo>
        <ECGridIDTo>int</ECGridIDTo>
        <RouterID>int</RouterID>
        <Bytes>long</Bytes>
        <StatusCode>string</StatusCode>
        <StatusDate>dateTime</StatusDate>
        <InterchangeHeader>string</InterchangeHeader>
        <standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</standard>
        <ParcelIDInbox>long</ParcelIDInbox>
      </InterchangeResendResult>
    </InterchangeResendResponse>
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
    <InterchangeResend xmlns="https://os.ecgrid.io/">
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
    <InterchangeResendResponse xmlns="https://os.ecgrid.io/">
      <InterchangeResendResult>
        <Id>long</Id>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <ECGridIDFrom>int</ECGridIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <MailboxIDTo>int</MailboxIDTo>
        <ECGridIDTo>int</ECGridIDTo>
        <RouterID>int</RouterID>
        <Bytes>long</Bytes>
        <StatusCode>string</StatusCode>
        <StatusDate>dateTime</StatusDate>
        <InterchangeHeader>string</InterchangeHeader>
        <standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</standard>
        <ParcelIDInbox>long</ParcelIDInbox>
      </InterchangeResendResult>
    </InterchangeResendResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/InterchangeResend?SessionID=string&InterchangeID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<InterchangeIDStatus xmlns="https://os.ecgrid.io/">
  <Id>long</Id>
  <InterchangeProcessDate>dateTime</InterchangeProcessDate>
  <NetworkIDFrom>int</NetworkIDFrom>
  <MailboxIDFrom>int</MailboxIDFrom>
  <ECGridIDFrom>int</ECGridIDFrom>
  <NetworkIDTo>int</NetworkIDTo>
  <MailboxIDTo>int</MailboxIDTo>
  <ECGridIDTo>int</ECGridIDTo>
  <RouterID>int</RouterID>
  <Bytes>long</Bytes>
  <StatusCode>string</StatusCode>
  <StatusDate>dateTime</StatusDate>
  <InterchangeHeader>string</InterchangeHeader>
  <standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</standard>
  <ParcelIDInbox>long</ParcelIDInbox>
</InterchangeIDStatus>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/InterchangeResend HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&InterchangeID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<InterchangeIDStatus xmlns="https://os.ecgrid.io/">
  <Id>long</Id>
  <InterchangeProcessDate>dateTime</InterchangeProcessDate>
  <NetworkIDFrom>int</NetworkIDFrom>
  <MailboxIDFrom>int</MailboxIDFrom>
  <ECGridIDFrom>int</ECGridIDFrom>
  <NetworkIDTo>int</NetworkIDTo>
  <MailboxIDTo>int</MailboxIDTo>
  <ECGridIDTo>int</ECGridIDTo>
  <RouterID>int</RouterID>
  <Bytes>long</Bytes>
  <StatusCode>string</StatusCode>
  <StatusDate>dateTime</StatusDate>
  <InterchangeHeader>string</InterchangeHeader>
  <standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</standard>
  <ParcelIDInbox>long</ParcelIDInbox>
</InterchangeIDStatus>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
