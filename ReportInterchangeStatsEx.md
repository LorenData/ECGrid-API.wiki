[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Interchange Statistics for the specified Network/Mailbox.

```C#
  public DataSet ReportInterchangeStatsEx(string SessionID,
                                          dateTime StartTime,
                                          dateTime EndTime,
                                          Direction Direction,
                                          int NetworkID,
                                          int MailboxID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [StartTime](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#starttime) - System.DateTime
  * [EndTime](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#endtime) - System.DateTime
  * [Direction](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#direction) - Direction
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer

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
SOAPAction: "https://os.ecgrid.io/ReportInterchangeStatsEx"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ReportInterchangeStatsEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <StartTime>dateTime</StartTime>
      <EndTime>dateTime</EndTime>
      <Direction>NoDir or OutBox or InBox</Direction>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
    </ReportInterchangeStatsEx>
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
    <ReportInterchangeStatsExResponse xmlns="https://os.ecgrid.io/">
      <ReportInterchangeStatsExResult>
        <xsd:schema>schema</xsd:schema>xml</ReportInterchangeStatsExResult>
    </ReportInterchangeStatsExResponse>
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
    <ReportInterchangeStatsEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <StartTime>dateTime</StartTime>
      <EndTime>dateTime</EndTime>
      <Direction>NoDir or OutBox or InBox</Direction>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
    </ReportInterchangeStatsEx>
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
    <ReportInterchangeStatsExResponse xmlns="https://os.ecgrid.io/">
      <ReportInterchangeStatsExResult>
        <xsd:schema>schema</xsd:schema>xml</ReportInterchangeStatsExResult>
    </ReportInterchangeStatsExResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ReportInterchangeStatsEx?SessionID=string&StartTime=string&EndTime=string&Direction=string&NetworkID=string&MailboxID=string HTTP/1.1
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
POST /v4.1/prod/ECGridOS.asmx/ReportInterchangeStatsEx HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&StartTime=string&EndTime=string&Direction=string&NetworkID=string&MailboxID=string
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
