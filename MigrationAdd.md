[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Add a Migration List for session network/mailbox.

```C#
  public int MigrationAdd(string SessionID,
                          string Name,
                          dateTime Scheduled,
                          int TargetNetworkId,
                          int TargetMailboxId,
                          MigrationStatus Status)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [Name](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#name) - String
  * [Scheduled](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#scheduled) - dateTime
  * [TargetNetworkId](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#targetnetworkid) - int
  * [TargetMailboxId](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#targetmailboxid) - int
  * [Status](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#status) - NetworkStatus

***

## Returns

   int

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/MigrationAdd"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <MigrationAdd xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <Name>string</Name>
      <Scheduled>dateTime</Scheduled>
      <TargetNetworkId>int</TargetNetworkId>
      <TargetMailboxId>int</TargetMailboxId>
      <Status>All or Canceled or Planned or Requested or Confirmed or Active or Completed</Status>
    </MigrationAdd>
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
    <MigrationAddResponse xmlns="https://os.ecgrid.io/">
      <MigrationAddResult>int</MigrationAddResult>
    </MigrationAddResponse>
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
    <MigrationAdd xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <Name>string</Name>
      <Scheduled>dateTime</Scheduled>
      <TargetNetworkId>int</TargetNetworkId>
      <TargetMailboxId>int</TargetMailboxId>
      <Status>All or Canceled or Planned or Requested or Confirmed or Active or Completed</Status>
    </MigrationAdd>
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
    <MigrationAddResponse xmlns="https://os.ecgrid.io/">
      <MigrationAddResult>int</MigrationAddResult>
    </MigrationAddResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/MigrationAdd?SessionID=string&Name=string&Scheduled=string&TargetNetworkId=string&TargetMailboxId=string&Status=string HTTP/1.1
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
POST /v4.1/prod/ECGridOS.asmx/MigrationAdd HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&Name=string&Scheduled=string&TargetNetworkId=string&TargetMailboxId=string&Status=string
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
