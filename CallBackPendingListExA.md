[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

List of all Pending CallBackQueue records for Specified Network/Mailbox.

```C#
  public CallBackQueueIDInfo[] CallBackPendingListExA(string SessionID,
                                                      int NetworkID,
                                                      int MailboxID,
                                                      string NetworkExclude)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [NetworkExclude](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkexclude) - string

***

## Returns

   [CallBackQueueIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/CallBackQueueIDInfo)

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/CallBackPendingListExA"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CallBackPendingListExA xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <NetworkExclude>string</NetworkExclude>
    </CallBackPendingListExA>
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
    <CallBackPendingListExAResponse xmlns="https://os.ecgrid.io/">
      <CallBackPendingListExAResult>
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
            <HTTPAuthentication xsi:nil="true" />
            <CallBackQueue xsi:nil="true" />
          </CallBackEvent>
          <CallsRemaining>short</CallsRemaining>
          <NextCall>dateTime</NextCall>
          <Status>Active or Pending or Completed or Error or Canceled</Status>
          <ObjectID>long</ObjectID>
          <UserID>int</UserID>
          <Test>boolean</Test>
          <CallBackLog>
            <CallBackLogInfo xsi:nil="true" />
            <CallBackLogInfo xsi:nil="true" />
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
            <HTTPAuthentication xsi:nil="true" />
            <CallBackQueue xsi:nil="true" />
          </CallBackEvent>
          <CallsRemaining>short</CallsRemaining>
          <NextCall>dateTime</NextCall>
          <Status>Active or Pending or Completed or Error or Canceled</Status>
          <ObjectID>long</ObjectID>
          <UserID>int</UserID>
          <Test>boolean</Test>
          <CallBackLog>
            <CallBackLogInfo xsi:nil="true" />
            <CallBackLogInfo xsi:nil="true" />
          </CallBackLog>
        </CallBackQueueIDInfo>
      </CallBackPendingListExAResult>
    </CallBackPendingListExAResponse>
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
    <CallBackPendingListExA xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <NetworkExclude>string</NetworkExclude>
    </CallBackPendingListExA>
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
    <CallBackPendingListExAResponse xmlns="https://os.ecgrid.io/">
      <CallBackPendingListExAResult>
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
            <HTTPAuthentication xsi:nil="true" />
            <CallBackQueue xsi:nil="true" />
          </CallBackEvent>
          <CallsRemaining>short</CallsRemaining>
          <NextCall>dateTime</NextCall>
          <Status>Active or Pending or Completed or Error or Canceled</Status>
          <ObjectID>long</ObjectID>
          <UserID>int</UserID>
          <Test>boolean</Test>
          <CallBackLog>
            <CallBackLogInfo xsi:nil="true" />
            <CallBackLogInfo xsi:nil="true" />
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
            <HTTPAuthentication xsi:nil="true" />
            <CallBackQueue xsi:nil="true" />
          </CallBackEvent>
          <CallsRemaining>short</CallsRemaining>
          <NextCall>dateTime</NextCall>
          <Status>Active or Pending or Completed or Error or Canceled</Status>
          <ObjectID>long</ObjectID>
          <UserID>int</UserID>
          <Test>boolean</Test>
          <CallBackLog>
            <CallBackLogInfo xsi:nil="true" />
            <CallBackLogInfo xsi:nil="true" />
          </CallBackLog>
        </CallBackQueueIDInfo>
      </CallBackPendingListExAResult>
    </CallBackPendingListExAResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/CallBackPendingListExA?SessionID=string&NetworkID=string&MailboxID=string&NetworkExclude=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfCallBackQueueIDInfo xmlns="https://os.ecgrid.io/">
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
      <HTTPAuthentication>
        <Type>None or Basic or Digest or Certificate</Type>
        <User>string</User>
        <Password>string</Password>
      </HTTPAuthentication>
      <CallBackQueue>
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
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
      <HTTPAuthentication>
        <Type>None or Basic or Digest or Certificate</Type>
        <User>string</User>
        <Password>string</Password>
      </HTTPAuthentication>
      <CallBackQueue>
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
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
</ArrayOfCallBackQueueIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/CallBackPendingListExA HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&NetworkExclude=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfCallBackQueueIDInfo xmlns="https://os.ecgrid.io/">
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
      <HTTPAuthentication>
        <Type>None or Basic or Digest or Certificate</Type>
        <User>string</User>
        <Password>string</Password>
      </HTTPAuthentication>
      <CallBackQueue>
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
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
        <CallBackLogID>int</CallBackLogID>
        <Date>dateTime</Date>
        <CallNumber>short</CallNumber>
        <ReturnCode>int</ReturnCode>
        <Message>string</Message>
      </CallBackLogInfo>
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
      <HTTPAuthentication>
        <Type>None or Basic or Digest or Certificate</Type>
        <User>string</User>
        <Password>string</Password>
      </HTTPAuthentication>
      <CallBackQueue>
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <CallBackQueueIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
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
</ArrayOfCallBackQueueIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
