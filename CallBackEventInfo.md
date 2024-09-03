[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

List CallBack Event by CallBackEventID

```C#
  public int CallBackEventInfo(string SessionID,
                               int CallBackEventID,
                               short QueueCount)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [CallBackEventID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#callbackeventid) - int
  * [QueueCount](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#queuecount) - short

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
SOAPAction: "https://os.ecgrid.io/CallBackEventInfo"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CallBackEventInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <CallBackEventID>int</CallBackEventID>
      <QueueCount>short</QueueCount>
    </CallBackEventInfo>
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
    <CallBackEventInfoResponse xmlns="https://os.ecgrid.io/">
      <CallBackEventInfoResult>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication>
          <Type>None or Basic or Digest or Certificate</Type>
          <User>string</User>
          <Password>string</Password>
        </HTTPAuthentication>
        <CallBackQueue>
          <CallBackQueueIDInfo>
            <CallBackQueueID>long</CallBackQueueID>
            <Date>dateTime</Date>
            <CallBackEvent xsi:nil="true" />
            <CallsRemaining>short</CallsRemaining>
            <NextCall>dateTime</NextCall>
            <Status>Active or Pending or Completed or Error or Canceled</Status>
            <ObjectID>long</ObjectID>
            <UserID>int</UserID>
            <Test>boolean</Test>
            <CallBackLog xsi:nil="true" />
          </CallBackQueueIDInfo>
          <CallBackQueueIDInfo>
            <CallBackQueueID>long</CallBackQueueID>
            <Date>dateTime</Date>
            <CallBackEvent xsi:nil="true" />
            <CallsRemaining>short</CallsRemaining>
            <NextCall>dateTime</NextCall>
            <Status>Active or Pending or Completed or Error or Canceled</Status>
            <ObjectID>long</ObjectID>
            <UserID>int</UserID>
            <Test>boolean</Test>
            <CallBackLog xsi:nil="true" />
          </CallBackQueueIDInfo>
        </CallBackQueue>
      </CallBackEventInfoResult>
    </CallBackEventInfoResponse>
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
    <CallBackEventInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <CallBackEventID>int</CallBackEventID>
      <QueueCount>short</QueueCount>
    </CallBackEventInfo>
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
    <CallBackEventInfoResponse xmlns="https://os.ecgrid.io/">
      <CallBackEventInfoResult>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication>
          <Type>None or Basic or Digest or Certificate</Type>
          <User>string</User>
          <Password>string</Password>
        </HTTPAuthentication>
        <CallBackQueue>
          <CallBackQueueIDInfo>
            <CallBackQueueID>long</CallBackQueueID>
            <Date>dateTime</Date>
            <CallBackEvent xsi:nil="true" />
            <CallsRemaining>short</CallsRemaining>
            <NextCall>dateTime</NextCall>
            <Status>Active or Pending or Completed or Error or Canceled</Status>
            <ObjectID>long</ObjectID>
            <UserID>int</UserID>
            <Test>boolean</Test>
            <CallBackLog xsi:nil="true" />
          </CallBackQueueIDInfo>
          <CallBackQueueIDInfo>
            <CallBackQueueID>long</CallBackQueueID>
            <Date>dateTime</Date>
            <CallBackEvent xsi:nil="true" />
            <CallsRemaining>short</CallsRemaining>
            <NextCall>dateTime</NextCall>
            <Status>Active or Pending or Completed or Error or Canceled</Status>
            <ObjectID>long</ObjectID>
            <UserID>int</UserID>
            <Test>boolean</Test>
            <CallBackLog xsi:nil="true" />
          </CallBackQueueIDInfo>
        </CallBackQueue>
      </CallBackEventInfoResult>
    </CallBackEventInfoResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/CallBackEventInfo?SessionID=string&CallBackEventID=string&QueueCount=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CallBackEventIDInfo xmlns="https://os.ecgrid.io/">
  <CallBackEventID>int</CallBackEventID>
  <NetworkID>int</NetworkID>
  <MailboxID>int</MailboxID>
  <UserID>int</UserID>
  <Created>dateTime</Created>
  <Modified>dateTime</Modified>
  <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
  <ObjectStatus>short</ObjectStatus>
  <StatusCode>string</StatusCode>
  <Direction>NoDir or OutBox or InBox</Direction>
  <Frequency>short</Frequency>
  <MaxCalls>short</MaxCalls>
  <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
  <URL>string</URL>
  <HTTPAuthentication>
    <Type>None or Basic or Digest or Certificate</Type>
    <User>string</User>
    <Password>string</Password>
  </HTTPAuthentication>
  <CallBackQueue>
    <CallBackQueueIDInfo>
      <CallBackQueueID>long</CallBackQueueID>
      <Date>dateTime</Date>
      <CallBackEvent>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueue d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackEvent>
      <CallsRemaining>short</CallsRemaining>
      <NextCall>dateTime</NextCall>
      <Status>Active or Pending or Completed or Error or Canceled</Status>
      <ObjectID>long</ObjectID>
      <UserID>int</UserID>
      <Test>boolean</Test>
      <CallBackLog>
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackLog>
    </CallBackQueueIDInfo>
    <CallBackQueueIDInfo>
      <CallBackQueueID>long</CallBackQueueID>
      <Date>dateTime</Date>
      <CallBackEvent>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueue d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackEvent>
      <CallsRemaining>short</CallsRemaining>
      <NextCall>dateTime</NextCall>
      <Status>Active or Pending or Completed or Error or Canceled</Status>
      <ObjectID>long</ObjectID>
      <UserID>int</UserID>
      <Test>boolean</Test>
      <CallBackLog>
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackLog>
    </CallBackQueueIDInfo>
  </CallBackQueue>
</CallBackEventIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/CallBackEventInfo HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&CallBackEventID=string&QueueCount=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CallBackEventIDInfo xmlns="https://os.ecgrid.io/">
  <CallBackEventID>int</CallBackEventID>
  <NetworkID>int</NetworkID>
  <MailboxID>int</MailboxID>
  <UserID>int</UserID>
  <Created>dateTime</Created>
  <Modified>dateTime</Modified>
  <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
  <ObjectStatus>short</ObjectStatus>
  <StatusCode>string</StatusCode>
  <Direction>NoDir or OutBox or InBox</Direction>
  <Frequency>short</Frequency>
  <MaxCalls>short</MaxCalls>
  <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
  <URL>string</URL>
  <HTTPAuthentication>
    <Type>None or Basic or Digest or Certificate</Type>
    <User>string</User>
    <Password>string</Password>
  </HTTPAuthentication>
  <CallBackQueue>
    <CallBackQueueIDInfo>
      <CallBackQueueID>long</CallBackQueueID>
      <Date>dateTime</Date>
      <CallBackEvent>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueue d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackEvent>
      <CallsRemaining>short</CallsRemaining>
      <NextCall>dateTime</NextCall>
      <Status>Active or Pending or Completed or Error or Canceled</Status>
      <ObjectID>long</ObjectID>
      <UserID>int</UserID>
      <Test>boolean</Test>
      <CallBackLog>
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackLog>
    </CallBackQueueIDInfo>
    <CallBackQueueIDInfo>
      <CallBackQueueID>long</CallBackQueueID>
      <Date>dateTime</Date>
      <CallBackEvent>
        <CallBackEventID>int</CallBackEventID>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UserID>int</UserID>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <SystemObject>System or User or Network or Mailbox or ECGridID or Interconnect or Migration or Parcel or Interchange or CarbonCopy or CallBackEvent or AS2 or Comm or GISB or ParcelNotes or InterconnectNote or PriceList or Contract or Invoice</SystemObject>
        <ObjectStatus>short</ObjectStatus>
        <StatusCode>string</StatusCode>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Frequency>short</Frequency>
        <MaxCalls>short</MaxCalls>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <URL>string</URL>
        <HTTPAuthentication d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueue d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackEvent>
      <CallsRemaining>short</CallsRemaining>
      <NextCall>dateTime</NextCall>
      <Status>Active or Pending or Completed or Error or Canceled</Status>
      <ObjectID>long</ObjectID>
      <UserID>int</UserID>
      <Test>boolean</Test>
      <CallBackLog>
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackLogInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackLog>
    </CallBackQueueIDInfo>
  </CallBackQueue>
</CallBackEventIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
