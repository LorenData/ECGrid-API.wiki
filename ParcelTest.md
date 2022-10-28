[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Send a test Parcel.

```C#
  public int ParcelTest(string SessionID,
                        int ECGridIDFrom,
                        int ECGridIDTo,
                        EDIStandard DocumentType)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [ECGridIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididfrom) - Integer
  * [ECGridIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididto) - Integer
  * [DocumentType](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#documenttype) - EDIStandard

***

## Returns

   int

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
            int ECGridIDFrom = 567;
            int ECGridIDTo = 4844;

            int ParcelTestResults = ECGrid.ParcelTest(SessionID, ECGridIDFrom, ECGridIDTo,ECGridService.EDIStandard.X12);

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
SOAPAction: "https://os.ecgrid.io/ParcelTest"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelTest xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <DocumentType>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</DocumentType>
    </ParcelTest>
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
    <ParcelTestResponse xmlns="https://os.ecgrid.io/">
      <ParcelTestResult>int</ParcelTestResult>
    </ParcelTestResponse>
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
    <ParcelTest xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <DocumentType>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</DocumentType>
    </ParcelTest>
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
    <ParcelTestResponse xmlns="https://os.ecgrid.io/">
      <ParcelTestResult>int</ParcelTestResult>
    </ParcelTestResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ParcelTest?SessionID=string&ECGridIDFrom=string&ECGridIDTo=string&DocumentType=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="https://os.ecgrid.io/">int</int>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ParcelTest HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&ECGridIDFrom=string&ECGridIDTo=string&DocumentType=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="https://os.ecgrid.io/">int</int>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
