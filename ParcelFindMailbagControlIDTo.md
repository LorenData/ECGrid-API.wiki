[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Find Parcel by receiver MailbagControlID (e.g. X12.56 MailbagID or AS2-MessageID).

```C#
  public ParcelIDInfo[] ParcelFindMailbagControlIDTo(string SessionID,
                                                     int NetworkID,
                                                     int MailboxID,
                                                     dateTime BeginDate,
                                                     dateTime EndDate,
                                                     string MailbagControlID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [BeginDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#begindate) - System.DateTime
  * [EndDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#enddate) - System.DateTime
  * [MailbagControlID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailbagcontrolid) - String

***

## Returns

   [ParcelIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/ParcelIDInfo)

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/ParcelFindMailbagControlIDTo"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelFindMailbagControlIDTo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <MailbagControlID>string</MailbagControlID>
    </ParcelFindMailbagControlIDTo>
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
    <ParcelFindMailbagControlIDToResponse xmlns="https://os.ecgrid.io/">
      <ParcelFindMailbagControlIDToResult>
        <ParcelIDInfo>
          <ParcelBytes>int</ParcelBytes>
          <ParcelDate>dateTime</ParcelDate>
          <ActualBytes>int</ActualBytes>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <MailboxNameFrom>string</MailboxNameFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <MailboxNameTo>string</MailboxNameTo>
          <FileName>string</FileName>
          <MailbagControlID>string</MailbagControlID>
          <ArchiveDate>dateTime</ArchiveDate>
          <StatusDate>dateTime</StatusDate>
          <StatusCode>string</StatusCode>
          <StatusMessage>string</StatusMessage>
          <LocalStatus>short</LocalStatus>
          <LocalStatusDate>dateTime</LocalStatusDate>
          <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
          <Acknowledgment>string</Acknowledgment>
          <Direction>NoDir or OutBox or InBox</Direction>
          <Interchanges>
            <InterchangeIDInfo xsi:nil="true" />
            <InterchangeIDInfo xsi:nil="true" />
          </Interchanges>
          <Log>
            <ManifestInfo xsi:nil="true" />
            <ManifestInfo xsi:nil="true" />
          </Log>
          <ParcelID>long</ParcelID>
        </ParcelIDInfo>
        <ParcelIDInfo>
          <ParcelBytes>int</ParcelBytes>
          <ParcelDate>dateTime</ParcelDate>
          <ActualBytes>int</ActualBytes>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <MailboxNameFrom>string</MailboxNameFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <MailboxNameTo>string</MailboxNameTo>
          <FileName>string</FileName>
          <MailbagControlID>string</MailbagControlID>
          <ArchiveDate>dateTime</ArchiveDate>
          <StatusDate>dateTime</StatusDate>
          <StatusCode>string</StatusCode>
          <StatusMessage>string</StatusMessage>
          <LocalStatus>short</LocalStatus>
          <LocalStatusDate>dateTime</LocalStatusDate>
          <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
          <Acknowledgment>string</Acknowledgment>
          <Direction>NoDir or OutBox or InBox</Direction>
          <Interchanges>
            <InterchangeIDInfo xsi:nil="true" />
            <InterchangeIDInfo xsi:nil="true" />
          </Interchanges>
          <Log>
            <ManifestInfo xsi:nil="true" />
            <ManifestInfo xsi:nil="true" />
          </Log>
          <ParcelID>long</ParcelID>
        </ParcelIDInfo>
      </ParcelFindMailbagControlIDToResult>
    </ParcelFindMailbagControlIDToResponse>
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
    <ParcelFindMailbagControlIDTo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <MailbagControlID>string</MailbagControlID>
    </ParcelFindMailbagControlIDTo>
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
    <ParcelFindMailbagControlIDToResponse xmlns="https://os.ecgrid.io/">
      <ParcelFindMailbagControlIDToResult>
        <ParcelIDInfo>
          <ParcelBytes>int</ParcelBytes>
          <ParcelDate>dateTime</ParcelDate>
          <ActualBytes>int</ActualBytes>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <MailboxNameFrom>string</MailboxNameFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <MailboxNameTo>string</MailboxNameTo>
          <FileName>string</FileName>
          <MailbagControlID>string</MailbagControlID>
          <ArchiveDate>dateTime</ArchiveDate>
          <StatusDate>dateTime</StatusDate>
          <StatusCode>string</StatusCode>
          <StatusMessage>string</StatusMessage>
          <LocalStatus>short</LocalStatus>
          <LocalStatusDate>dateTime</LocalStatusDate>
          <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
          <Acknowledgment>string</Acknowledgment>
          <Direction>NoDir or OutBox or InBox</Direction>
          <Interchanges>
            <InterchangeIDInfo xsi:nil="true" />
            <InterchangeIDInfo xsi:nil="true" />
          </Interchanges>
          <Log>
            <ManifestInfo xsi:nil="true" />
            <ManifestInfo xsi:nil="true" />
          </Log>
          <ParcelID>long</ParcelID>
        </ParcelIDInfo>
        <ParcelIDInfo>
          <ParcelBytes>int</ParcelBytes>
          <ParcelDate>dateTime</ParcelDate>
          <ActualBytes>int</ActualBytes>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <MailboxNameFrom>string</MailboxNameFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <MailboxNameTo>string</MailboxNameTo>
          <FileName>string</FileName>
          <MailbagControlID>string</MailbagControlID>
          <ArchiveDate>dateTime</ArchiveDate>
          <StatusDate>dateTime</StatusDate>
          <StatusCode>string</StatusCode>
          <StatusMessage>string</StatusMessage>
          <LocalStatus>short</LocalStatus>
          <LocalStatusDate>dateTime</LocalStatusDate>
          <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
          <Acknowledgment>string</Acknowledgment>
          <Direction>NoDir or OutBox or InBox</Direction>
          <Interchanges>
            <InterchangeIDInfo xsi:nil="true" />
            <InterchangeIDInfo xsi:nil="true" />
          </Interchanges>
          <Log>
            <ManifestInfo xsi:nil="true" />
            <ManifestInfo xsi:nil="true" />
          </Log>
          <ParcelID>long</ParcelID>
        </ParcelIDInfo>
      </ParcelFindMailbagControlIDToResult>
    </ParcelFindMailbagControlIDToResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ParcelFindMailbagControlIDTo?SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&MailbagControlID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfParcelIDInfo xmlns="https://os.ecgrid.io/">
  <ParcelIDInfo>
    <ParcelBytes>int</ParcelBytes>
    <ParcelDate>dateTime</ParcelDate>
    <ActualBytes>int</ActualBytes>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <MailboxNameFrom>string</MailboxNameFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <MailboxNameTo>string</MailboxNameTo>
    <FileName>string</FileName>
    <MailbagControlID>string</MailbagControlID>
    <ArchiveDate>dateTime</ArchiveDate>
    <StatusDate>dateTime</StatusDate>
    <StatusCode>string</StatusCode>
    <StatusMessage>string</StatusMessage>
    <LocalStatus>short</LocalStatus>
    <LocalStatusDate>dateTime</LocalStatusDate>
    <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
    <Acknowledgment>string</Acknowledgment>
    <Direction>NoDir or OutBox or InBox</Direction>
    <Interchanges>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
    </Interchanges>
    <Log>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
    </Log>
    <ParcelID>long</ParcelID>
  </ParcelIDInfo>
  <ParcelIDInfo>
    <ParcelBytes>int</ParcelBytes>
    <ParcelDate>dateTime</ParcelDate>
    <ActualBytes>int</ActualBytes>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <MailboxNameFrom>string</MailboxNameFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <MailboxNameTo>string</MailboxNameTo>
    <FileName>string</FileName>
    <MailbagControlID>string</MailbagControlID>
    <ArchiveDate>dateTime</ArchiveDate>
    <StatusDate>dateTime</StatusDate>
    <StatusCode>string</StatusCode>
    <StatusMessage>string</StatusMessage>
    <LocalStatus>short</LocalStatus>
    <LocalStatusDate>dateTime</LocalStatusDate>
    <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
    <Acknowledgment>string</Acknowledgment>
    <Direction>NoDir or OutBox or InBox</Direction>
    <Interchanges>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
    </Interchanges>
    <Log>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
    </Log>
    <ParcelID>long</ParcelID>
  </ParcelIDInfo>
</ArrayOfParcelIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ParcelFindMailbagControlIDTo HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&MailbagControlID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfParcelIDInfo xmlns="https://os.ecgrid.io/">
  <ParcelIDInfo>
    <ParcelBytes>int</ParcelBytes>
    <ParcelDate>dateTime</ParcelDate>
    <ActualBytes>int</ActualBytes>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <MailboxNameFrom>string</MailboxNameFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <MailboxNameTo>string</MailboxNameTo>
    <FileName>string</FileName>
    <MailbagControlID>string</MailbagControlID>
    <ArchiveDate>dateTime</ArchiveDate>
    <StatusDate>dateTime</StatusDate>
    <StatusCode>string</StatusCode>
    <StatusMessage>string</StatusMessage>
    <LocalStatus>short</LocalStatus>
    <LocalStatusDate>dateTime</LocalStatusDate>
    <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
    <Acknowledgment>string</Acknowledgment>
    <Direction>NoDir or OutBox or InBox</Direction>
    <Interchanges>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
    </Interchanges>
    <Log>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
    </Log>
    <ParcelID>long</ParcelID>
  </ParcelIDInfo>
  <ParcelIDInfo>
    <ParcelBytes>int</ParcelBytes>
    <ParcelDate>dateTime</ParcelDate>
    <ActualBytes>int</ActualBytes>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <MailboxNameFrom>string</MailboxNameFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <MailboxNameTo>string</MailboxNameTo>
    <FileName>string</FileName>
    <MailbagControlID>string</MailbagControlID>
    <ArchiveDate>dateTime</ArchiveDate>
    <StatusDate>dateTime</StatusDate>
    <StatusCode>string</StatusCode>
    <StatusMessage>string</StatusMessage>
    <LocalStatus>short</LocalStatus>
    <LocalStatusDate>dateTime</LocalStatusDate>
    <Valid>Pending or Invalid or Valid or PartialValid or ValidNoneRouted or Duplicate or ZeroByte or VallidRouted or ValidPartialRouted or ValidNoneRoutedx</Valid>
    <Acknowledgment>string</Acknowledgment>
    <Direction>NoDir or OutBox or InBox</Direction>
    <Interchanges>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
      <InterchangeIDInfo>
        <InterchangeID>int</InterchangeID>
        <InterchangeProcessDate>dateTime</InterchangeProcessDate>
        <NetworkIDFrom>int</NetworkIDFrom>
        <NetworkNameFrom>string</NetworkNameFrom>
        <MailboxIDFrom>int</MailboxIDFrom>
        <NetworkIDTo>int</NetworkIDTo>
        <NetworkNameTo>string</NetworkNameTo>
        <MailboxIDTo>int</MailboxIDTo>
        <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary or PEPPOL</Standard>
        <Bytes>int</Bytes>
        <InterchangeControlID>string</InterchangeControlID>
        <InterchangeDateTime>dateTime</InterchangeDateTime>
        <ArchiveDate>dateTime</ArchiveDate>
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <DocumentType>string</DocumentType>
        <Header>string</Header>
        <TPFrom d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <TPTo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Parcels d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </InterchangeIDInfo>
    </Interchanges>
    <Log>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
      <ManifestInfo>
        <ManifestDate>dateTime</ManifestDate>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <Type>System or Error or Manual or ECGridOS</Type>
        <ParcelID>long</ParcelID>
        <InterchangeID>long</InterchangeID>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <StatusColor>string</StatusColor>
      </ManifestInfo>
    </Log>
    <ParcelID>long</ParcelID>
  </ParcelIDInfo>
</ArrayOfParcelIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
