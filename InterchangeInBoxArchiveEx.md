[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

InBox Interchange List for a specified Network/Mailbox.

```C#
  public short InterchangeInBoxArchiveEx(string SessionID,
                                         int NetworkID,
                                         int MailboxID,
                                         dateTime BeginDate,
                                         dateTime EndDate,
                                         int ECGridIDFrom,
                                         int ECGridIDTo,
                                         string InterchangeControlID,
                                         short PageNo,
                                         short RecordsPerPage)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [BeginDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#begindate) - System.DateTime
  * [EndDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#enddate) - System.DateTime
  * [ECGridIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididfrom) - Integer
  * [ECGridIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididto) - Integer
  * [InterchangeControlID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interchangecontrolid) - String
  * [PageNo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#pageno) - Short
  * [RecordsPerPage](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#recordsperpage) - Short

***

## Returns

   short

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
            int NetworkID = 976;
            int MailboxID = 646;
            DateTime BeginDate = DateTime.Now.AddDays(-7);
            DateTime EndDate = DateTime.Now;
            int ECGridIDFrom = 14616;
            int ECGridIDTo = 135;
            string InterchangeControlID = "0004566";
            short PageNo = 3;
            short RecordsPerPage = 25;

            ECGridService.InterchangeIDInfoCollection InterchangesReturned = ECGrid.InterchangeInBoxArchiveEx(SessionID, NetworkID, MailboxID, BeginDate, EndDate, ECGridIDFrom, ECGridIDTo, InterchangeControlID, PageNo, RecordsPerPage);

            Console.WriteLine(InterchangesReturned.Count);
            if (InterchangesReturned.Count > 0)
            {
                ECGridService.InterchangeIDInfo[] InboxInterchanges = InterchangesReturned.InterchangeIDInfoList;

                foreach (var Interchange in InboxInterchanges)
                {
                    Console.WriteLine(Interchange.DocumentType);
                    Console.WriteLine(Interchange.InterchangeControlID);
                    Console.WriteLine(Interchange.TPFrom);
                    Console.WriteLine(Interchange.TPTo);
                }
            }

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
SOAPAction: "https://os.ecgrid.io/InterchangeInBoxArchiveEx"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterchangeInBoxArchiveEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <InterchangeControlID>string</InterchangeControlID>
      <PageNo>short</PageNo>
      <RecordsPerPage>short</RecordsPerPage>
    </InterchangeInBoxArchiveEx>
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
    <InterchangeInBoxArchiveExResponse xmlns="https://os.ecgrid.io/">
      <InterchangeInBoxArchiveExResult>
        <PageSize>short</PageSize>
        <PageNumber>short</PageNumber>
        <Count>int</Count>
        <TotalRecords>int</TotalRecords>
        <TotalPages>short</TotalPages>
        <InterchangeIDInfoList>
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
        </InterchangeIDInfoList>
      </InterchangeInBoxArchiveExResult>
    </InterchangeInBoxArchiveExResponse>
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
    <InterchangeInBoxArchiveEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <InterchangeControlID>string</InterchangeControlID>
      <PageNo>short</PageNo>
      <RecordsPerPage>short</RecordsPerPage>
    </InterchangeInBoxArchiveEx>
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
    <InterchangeInBoxArchiveExResponse xmlns="https://os.ecgrid.io/">
      <InterchangeInBoxArchiveExResult>
        <PageSize>short</PageSize>
        <PageNumber>short</PageNumber>
        <Count>int</Count>
        <TotalRecords>int</TotalRecords>
        <TotalPages>short</TotalPages>
        <InterchangeIDInfoList>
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
        </InterchangeIDInfoList>
      </InterchangeInBoxArchiveExResult>
    </InterchangeInBoxArchiveExResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/InterchangeInBoxArchiveEx?SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&ECGridIDFrom=string&ECGridIDTo=string&InterchangeControlID=string&PageNo=string&RecordsPerPage=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<InterchangeIDInfoCollection xmlns="https://os.ecgrid.io/">
  <PageSize>short</PageSize>
  <PageNumber>short</PageNumber>
  <Count>int</Count>
  <TotalRecords>int</TotalRecords>
  <TotalPages>short</TotalPages>
  <InterchangeIDInfoList>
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
  </InterchangeIDInfoList>
</InterchangeIDInfoCollection>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/InterchangeInBoxArchiveEx HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&ECGridIDFrom=string&ECGridIDTo=string&InterchangeControlID=string&PageNo=string&RecordsPerPage=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<InterchangeIDInfoCollection xmlns="https://os.ecgrid.io/">
  <PageSize>short</PageSize>
  <PageNumber>short</PageNumber>
  <Count>int</Count>
  <TotalRecords>int</TotalRecords>
  <TotalPages>short</TotalPages>
  <InterchangeIDInfoList>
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
  </InterchangeIDInfoList>
</InterchangeIDInfoCollection>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
