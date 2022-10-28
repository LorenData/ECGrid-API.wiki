[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Mailbox Interchange Statistics for the Session Network/Mailbox.

```C#
  public DataSet ReportMailboxInterchangeStats(string SessionID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID

***

## Returns

   [DataSet](https://github.com/LorenData/ECGridOS_API/wiki/DataSet)

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/ReportMailboxInterchangeStats"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ReportMailboxInterchangeStats xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
    </ReportMailboxInterchangeStats>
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
    <ReportMailboxInterchangeStatsResponse xmlns="https://os.ecgrid.io/">
      <ReportMailboxInterchangeStatsResult>
        <xsd:schema>schema</xsd:schema>xml</ReportMailboxInterchangeStatsResult>
    </ReportMailboxInterchangeStatsResponse>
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
    <ReportMailboxInterchangeStats xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
    </ReportMailboxInterchangeStats>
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
    <ReportMailboxInterchangeStatsResponse xmlns="https://os.ecgrid.io/">
      <ReportMailboxInterchangeStatsResult>
        <xsd:schema>schema</xsd:schema>xml</ReportMailboxInterchangeStatsResult>
    </ReportMailboxInterchangeStatsResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ReportMailboxInterchangeStats?SessionID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<DataSet xmlns="https://os.ecgrid.io/">
  <schema xmlns="http://www.w3.org/2001/XMLSchema">schema</schema>xml</DataSet>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ReportMailboxInterchangeStats HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<DataSet xmlns="https://os.ecgrid.io/">
  <schema xmlns="http://www.w3.org/2001/XMLSchema">schema</schema>xml</DataSet>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
