[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Parcel Meta Information.

```C#
  public ParcelIDInfo ParcelInfo(string SessionID,
                        long ParcelID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#parcelid) - Long

***

## Returns

   int

***

## Remarks

This method returns detail for a specific Parcel.

While Parcels can contain multiple Interchanges, it is strongly discouraged on ECGrid. We recommend one Interchange per Parcel. However, many VANs still batch multiple Interchanges in a single Mailbag. It is anticipated that this method will be made predominately with InterchangeID := 0.

If there are multiple Interchanges in a Parcel, but some of the Interchanges are for other Network/Mailboxes to which the current User is not authorized, only the authorized Interchanges will be returned.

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
            long ParcelID = 56845;

            ECGridService.ParcelIDInfo ParcelInfoResults = ECGrid.ParcelInfo(SessionID, ParcelID);

            Console.WriteLine(ParcelInfoResults.ParcelID);
            Console.WriteLine(ParcelInfoResults.FileName);
            Console.WriteLine(ParcelInfoResults.Acknowledgment);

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
SOAPAction: "https://os.ecgrid.io/ParcelInfo"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
    </ParcelInfo>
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
    <ParcelInfoResponse xmlns="https://os.ecgrid.io/">
      <ParcelInfoResult>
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
            <InterchangeID>long</InterchangeID>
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
            <TPFrom xsi:nil="true" />
            <TPTo xsi:nil="true" />
            <Parcels xsi:nil="true" />
          </InterchangeIDInfo>
          <InterchangeIDInfo>
            <InterchangeID>long</InterchangeID>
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
            <TPFrom xsi:nil="true" />
            <TPTo xsi:nil="true" />
            <Parcels xsi:nil="true" />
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
      </ParcelInfoResult>
    </ParcelInfoResponse>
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
    <ParcelInfo xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
    </ParcelInfo>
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
    <ParcelInfoResponse xmlns="https://os.ecgrid.io/">
      <ParcelInfoResult>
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
            <InterchangeID>long</InterchangeID>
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
            <TPFrom xsi:nil="true" />
            <TPTo xsi:nil="true" />
            <Parcels xsi:nil="true" />
          </InterchangeIDInfo>
          <InterchangeIDInfo>
            <InterchangeID>long</InterchangeID>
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
            <TPFrom xsi:nil="true" />
            <TPTo xsi:nil="true" />
            <Parcels xsi:nil="true" />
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
      </ParcelInfoResult>
    </ParcelInfoResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ParcelInfo?SessionID=string&ParcelID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ParcelIDInfo xmlns="https://os.ecgrid.io/">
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
      <InterchangeID>long</InterchangeID>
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
      <TPFrom>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPFrom>
      <TPTo>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPTo>
      <Parcels>
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </Parcels>
    </InterchangeIDInfo>
    <InterchangeIDInfo>
      <InterchangeID>long</InterchangeID>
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
      <TPFrom>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPFrom>
      <TPTo>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPTo>
      <Parcels>
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </Parcels>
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
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ParcelInfo HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&ParcelID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ParcelIDInfo xmlns="https://os.ecgrid.io/">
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
      <InterchangeID>long</InterchangeID>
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
      <TPFrom>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPFrom>
      <TPTo>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPTo>
      <Parcels>
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </Parcels>
    </InterchangeIDInfo>
    <InterchangeIDInfo>
      <InterchangeID>long</InterchangeID>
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
      <TPFrom>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPFrom>
      <TPTo>
        <ECGridID>int</ECGridID>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Qualifier>string</Qualifier>
        <ID>string</ID>
        <Description>string</Description>
        <DataEMail>string</DataEMail>
        <MailboxDefault>boolean</MailboxDefault>
        <Status>Active or AutoRoute or Pending or Suspended or Terminated or Duplicate</Status>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <Owner d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <OwnerInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Config d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </TPTo>
      <Parcels>
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <ParcelIDInfo d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </Parcels>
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
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
