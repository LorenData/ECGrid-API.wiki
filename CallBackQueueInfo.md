[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Information for a a specific CallBackQueueID.

```C#
  public CallBackQueueIDInfo CallBackQueueInfo(string SessionID,
                               long CallBackQueueID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [CallBackQueueID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#callbackqueueid) - long

***

## Returns

   CallBackQueueIDInfo

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/CallBackQueueInfo"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CallBackQueueInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <CallBackQueueID>long</CallBackQueueID>
    </CallBackQueueInfo>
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
    <CallBackQueueInfoResponse xmlns="https://os.ecgrid.io/">
      <CallBackQueueInfoResult>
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
          <HTTPAuthentication>
            <Type>None or Basic or Digest or Certificate</Type>
            <User>string</User>
            <Password>string</Password>
          </HTTPAuthentication>
          <CallBackQueue>
            <CallBackQueueIDInfo xsi:nil="true" />
            <CallBackQueueIDInfo xsi:nil="true" />
          </CallBackQueue>
        </CallBackEvent>
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog>
          <CallBackLogInfo>
            <CallBackLogID>long</CallBackLogID>
            <Date>dateTime</Date>
            <CallNumber>short</CallNumber>
            <ReturnCode>int</ReturnCode>
            <Message>string</Message>
          </CallBackLogInfo>
          <CallBackLogInfo>
            <CallBackLogID>long</CallBackLogID>
            <Date>dateTime</Date>
            <CallNumber>short</CallNumber>
            <ReturnCode>int</ReturnCode>
            <Message>string</Message>
          </CallBackLogInfo>
        </CallBackLog>
      </CallBackQueueInfoResult>
    </CallBackQueueInfoResponse>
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
    <CallBackQueueInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <CallBackQueueID>long</CallBackQueueID>
    </CallBackQueueInfo>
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
    <CallBackQueueInfoResponse xmlns="https://os.ecgrid.io/">
      <CallBackQueueInfoResult>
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
          <HTTPAuthentication>
            <Type>None or Basic or Digest or Certificate</Type>
            <User>string</User>
            <Password>string</Password>
          </HTTPAuthentication>
          <CallBackQueue>
            <CallBackQueueIDInfo xsi:nil="true" />
            <CallBackQueueIDInfo xsi:nil="true" />
          </CallBackQueue>
        </CallBackEvent>
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog>
          <CallBackLogInfo>
            <CallBackLogID>long</CallBackLogID>
            <Date>dateTime</Date>
            <CallNumber>short</CallNumber>
            <ReturnCode>int</ReturnCode>
            <Message>string</Message>
          </CallBackLogInfo>
          <CallBackLogInfo>
            <CallBackLogID>long</CallBackLogID>
            <Date>dateTime</Date>
            <CallNumber>short</CallNumber>
            <ReturnCode>int</ReturnCode>
            <Message>string</Message>
          </CallBackLogInfo>
        </CallBackLog>
      </CallBackQueueInfoResult>
    </CallBackQueueInfoResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/CallBackQueueInfo?SessionID=string&CallBackQueueID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CallBackQueueIDInfo xmlns="https://os.ecgrid.io/">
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
    <HTTPAuthentication>
      <Type>None or Basic or Digest or Certificate</Type>
      <User>string</User>
      <Password>string</Password>
    </HTTPAuthentication>
    <CallBackQueue>
      <CallBackQueueIDInfo>
        <CallBackQueueID>long</CallBackQueueID>
        <Date>dateTime</Date>
        <CallBackEvent d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackQueueIDInfo>
      <CallBackQueueIDInfo>
        <CallBackQueueID>long</CallBackQueueID>
        <Date>dateTime</Date>
        <CallBackEvent d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackQueueIDInfo>
    </CallBackQueue>
  </CallBackEvent>
  <CallsRemaining>short</CallsRemaining>
  <NextCall>dateTime</NextCall>
  <Status>Active or Pending or Completed or Error or Canceled</Status>
  <ObjectID>long</ObjectID>
  <UserID>int</UserID>
  <Test>boolean</Test>
  <CallBackLog>
    <CallBackLogInfo>
      <CallBackLogID>long</CallBackLogID>
      <Date>dateTime</Date>
      <CallNumber>short</CallNumber>
      <ReturnCode>int</ReturnCode>
      <Message>string</Message>
    </CallBackLogInfo>
    <CallBackLogInfo>
      <CallBackLogID>long</CallBackLogID>
      <Date>dateTime</Date>
      <CallNumber>short</CallNumber>
      <ReturnCode>int</ReturnCode>
      <Message>string</Message>
    </CallBackLogInfo>
  </CallBackLog>
</CallBackQueueIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/CallBackQueueInfo HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&CallBackQueueID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CallBackQueueIDInfo xmlns="https://os.ecgrid.io/">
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
    <HTTPAuthentication>
      <Type>None or Basic or Digest or Certificate</Type>
      <User>string</User>
      <Password>string</Password>
    </HTTPAuthentication>
    <CallBackQueue>
      <CallBackQueueIDInfo>
        <CallBackQueueID>long</CallBackQueueID>
        <Date>dateTime</Date>
        <CallBackEvent d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackQueueIDInfo>
      <CallBackQueueIDInfo>
        <CallBackQueueID>long</CallBackQueueID>
        <Date>dateTime</Date>
        <CallBackEvent d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallsRemaining>short</CallsRemaining>
        <NextCall>dateTime</NextCall>
        <Status>Active or Pending or Completed or Error or Canceled</Status>
        <ObjectID>long</ObjectID>
        <UserID>int</UserID>
        <Test>boolean</Test>
        <CallBackLog d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </CallBackQueueIDInfo>
    </CallBackQueue>
  </CallBackEvent>
  <CallsRemaining>short</CallsRemaining>
  <NextCall>dateTime</NextCall>
  <Status>Active or Pending or Completed or Error or Canceled</Status>
  <ObjectID>long</ObjectID>
  <UserID>int</UserID>
  <Test>boolean</Test>
  <CallBackLog>
    <CallBackLogInfo>
      <CallBackLogID>long</CallBackLogID>
      <Date>dateTime</Date>
      <CallNumber>short</CallNumber>
      <ReturnCode>int</ReturnCode>
      <Message>string</Message>
    </CallBackLogInfo>
    <CallBackLogInfo>
      <CallBackLogID>long</CallBackLogID>
      <Date>dateTime</Date>
      <CallNumber>short</CallNumber>
      <ReturnCode>int</ReturnCode>
      <Message>string</Message>
    </CallBackLogInfo>
  </CallBackLog>
</CallBackQueueIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
