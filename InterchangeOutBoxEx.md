[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

OutBox Interchange List for a specified Network/Mailbox.

```C#
public InterchangeIDInfo[] InterchangeOutBoxEx(
                                            string SessionID, 
                                            int NetworkID,
                                            int MailboxID,
                                            System.DateTime BeginDate, 
                                            System.DateTime EndDate, 
                                            int ECGridIDFrom, 
                                            int ECGridIDTo, 
                                            string InterchangeControlID)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [BeginDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#begindate) - DateTime
  * [EndDate](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#enddate) - DateTime
  * [ECGridIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididfrom) - Integer
  * [ECGridIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididto) - Integer
  * [InterchangeControlID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interchangecontrolid) - String

***

## Returns

   [InterchangeIDInfo](https://github.com/LorenData/ECGridOS_API/wiki/InterchangeIDInfo)[]

***

## Remarks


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

            ECGridService.InterchangeIDInfo[] InterchangesReturned = ECGrid.InterchangeOutBoxEx(SessionID, NetworkID, MailboxID, BeginDate, EndDate, ECGridIDFrom, ECGridIDTo, InterchangeControlID);

           foreach (var Interchange in InterchangesReturned)
           {
               Console.WriteLine(Interchange.DocumentType);
               Console.WriteLine(Interchange.InterchangeControlID);
               Console.WriteLine(Interchange.TPFrom);
               Console.WriteLine(Interchange.TPTo);
           }

        }
    } // END USING
}
catch (Exception ex){ Console.WriteLine("Unhandled Exception: " + ex.ToString()); }
```

***

## SOAP 1.1 

The following is a sample SOAP 1.1 request and response. The placeholders shown need to be replaced with actual values.

```XML
POST /v3.2/prod/ecgridos.asmx HTTP/1.1
Host: ecgridos.net
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://ecgridos.net/InterchangeOutBoxEx"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterchangeOutBoxEx xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <InterchangeControlID>string</InterchangeControlID>
    </InterchangeOutBoxEx>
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
    <InterchangeOutBoxExResponse xmlns="http://ecgridos.net/">
      <InterchangeOutBoxExResult>
        <InterchangeIDInfo>
          <InterchangeID>long</InterchangeID>
          <InterchangeProcessDate>dateTime</InterchangeProcessDate>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
          <Bytes>int</Bytes>
          <InterchangeControlID>string</InterchangeControlID>
          <InterchangeDateTime>dateTime</InterchangeDateTime>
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
          </TPTo>
          <Parcels>
            <ParcelIDInfo xsi:nil="true" />
            <ParcelIDInfo xsi:nil="true" />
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
          <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
          <Bytes>int</Bytes>
          <InterchangeControlID>string</InterchangeControlID>
          <InterchangeDateTime>dateTime</InterchangeDateTime>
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
          </TPTo>
          <Parcels>
            <ParcelIDInfo xsi:nil="true" />
            <ParcelIDInfo xsi:nil="true" />
          </Parcels>
        </InterchangeIDInfo>
      </InterchangeOutBoxExResult>
    </InterchangeOutBoxExResponse>
  </soap:Body>
</soap:Envelope>
```

***

## SOAP 1.2

The following is a sample SOAP 1.2 request and response. The placeholders shown need to be replaced with actual values.

```XML
POST /v3.2/prod/ecgridos.asmx HTTP/1.1
Host: ecgridos.net
Content-Type: application/soap+xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<soap12:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap12="http://www.w3.org/2003/05/soap-envelope">
  <soap12:Body>
    <InterchangeOutBoxEx xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <BeginDate>dateTime</BeginDate>
      <EndDate>dateTime</EndDate>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <InterchangeControlID>string</InterchangeControlID>
    </InterchangeOutBoxEx>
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
    <InterchangeOutBoxExResponse xmlns="http://ecgridos.net/">
      <InterchangeOutBoxExResult>
        <InterchangeIDInfo>
          <InterchangeID>long</InterchangeID>
          <InterchangeProcessDate>dateTime</InterchangeProcessDate>
          <NetworkIDFrom>int</NetworkIDFrom>
          <NetworkNameFrom>string</NetworkNameFrom>
          <MailboxIDFrom>int</MailboxIDFrom>
          <NetworkIDTo>int</NetworkIDTo>
          <NetworkNameTo>string</NetworkNameTo>
          <MailboxIDTo>int</MailboxIDTo>
          <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
          <Bytes>int</Bytes>
          <InterchangeControlID>string</InterchangeControlID>
          <InterchangeDateTime>dateTime</InterchangeDateTime>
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
          </TPTo>
          <Parcels>
            <ParcelIDInfo xsi:nil="true" />
            <ParcelIDInfo xsi:nil="true" />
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
          <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
          <Bytes>int</Bytes>
          <InterchangeControlID>string</InterchangeControlID>
          <InterchangeDateTime>dateTime</InterchangeDateTime>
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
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
            <Owner xsi:nil="true" />
            <OwnerInfo xsi:nil="true" />
          </TPTo>
          <Parcels>
            <ParcelIDInfo xsi:nil="true" />
            <ParcelIDInfo xsi:nil="true" />
          </Parcels>
        </InterchangeIDInfo>
      </InterchangeOutBoxExResult>
    </InterchangeOutBoxExResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/InterchangeOutBoxEx?SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&ECGridIDFrom=string&ECGridIDTo=string&InterchangeControlID=string HTTP/1.1
Host: ecgridos.net
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfInterchangeIDInfo xmlns="http://ecgridos.net/">
  <InterchangeIDInfo>
    <InterchangeID>long</InterchangeID>
    <InterchangeProcessDate>dateTime</InterchangeProcessDate>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
    <Bytes>int</Bytes>
    <InterchangeControlID>string</InterchangeControlID>
    <InterchangeDateTime>dateTime</InterchangeDateTime>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
    </TPTo>
    <Parcels>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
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
    <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
    <Bytes>int</Bytes>
    <InterchangeControlID>string</InterchangeControlID>
    <InterchangeDateTime>dateTime</InterchangeDateTime>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
    </TPTo>
    <Parcels>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
    </Parcels>
  </InterchangeIDInfo>
</ArrayOfInterchangeIDInfo>
```

***

## HTTP POST

The following is a sample HTTP POST request and response. The placeholders shown need to be replaced with actual values.

```HTTP
POST /v3.2/prod/ecgridos.asmx/InterchangeOutBoxEx HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&BeginDate=string&EndDate=string&ECGridIDFrom=string&ECGridIDTo=string&InterchangeControlID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfInterchangeIDInfo xmlns="http://ecgridos.net/">
  <InterchangeIDInfo>
    <InterchangeID>long</InterchangeID>
    <InterchangeProcessDate>dateTime</InterchangeProcessDate>
    <NetworkIDFrom>int</NetworkIDFrom>
    <NetworkNameFrom>string</NetworkNameFrom>
    <MailboxIDFrom>int</MailboxIDFrom>
    <NetworkIDTo>int</NetworkIDTo>
    <NetworkNameTo>string</NetworkNameTo>
    <MailboxIDTo>int</MailboxIDTo>
    <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
    <Bytes>int</Bytes>
    <InterchangeControlID>string</InterchangeControlID>
    <InterchangeDateTime>dateTime</InterchangeDateTime>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
    </TPTo>
    <Parcels>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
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
    <Standard>X12 or EDIFACT or TRADACOMS or VDA or XML or TXT or PDF or Binary</Standard>
    <Bytes>int</Bytes>
    <InterchangeControlID>string</InterchangeControlID>
    <InterchangeDateTime>dateTime</InterchangeDateTime>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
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
      <Owner>
        <UserID>int</UserID>
        <LoginName>string</LoginName>
        <RecoveryQuestion>string</RecoveryQuestion>
        <FirstName>string</FirstName>
        <LastName>string</LastName>
        <Company>string</Company>
        <EMail>string</EMail>
        <Phone>string</Phone>
        <CellPhone>string</CellPhone>
        <CellCarrier>NoChange or Undefined or ATTCingular or Verizon or TMobile or SprintPCS or Nextel or Alltel or VirginMobile or ATTPreCingular or ATT or BoostMobile or USCellular or MetroPCS or Powertel</CellCarrier>
        <TimeZoneOffset>short</TimeZoneOffset>
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <LastLogin>dateTime</LastLogin>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <LockedOut>boolean</LockedOut>
        <OpenSessions>short</OpenSessions>
      </Owner>
      <OwnerInfo>
        <NetworkID>int</NetworkID>
        <NetworkName>string</NetworkName>
        <MailboxID>int</MailboxID>
        <MailboxName>string</MailboxName>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Effective>dateTime</Effective>
        <Expires>dateTime</Expires>
        <LastTraffic>dateTime</LastTraffic>
        <RoutingGroup>ProductionA or ProductionB or Migration1 or Migration2 or NetOpsOnly1 or NetOpsOnly2 or ManagedFileTransfer or SuperHub or Test or Suspense1 or Suspense2 or Suspense3</RoutingGroup>
      </OwnerInfo>
    </TPTo>
    <Parcels>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
      <ParcelIDInfo>
        <ParcelID>long</ParcelID>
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
        <StatusDate>dateTime</StatusDate>
        <StatusCode>string</StatusCode>
        <StatusMessage>string</StatusMessage>
        <LocalStatus>short</LocalStatus>
        <LocalStatusDate>dateTime</LocalStatusDate>
        <Valid>Pending or Invalid or Valid or ValidPartialRouted or ValidNoneRouted</Valid>
        <Acknowledgment>string</Acknowledgment>
        <Direction>NoDir or OutBox or InBox</Direction>
        <Interchanges d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
        <Log d5p1:nil="true" xmlns:d5p1="http://www.w3.org/2001/XMLSchema-instance" />
      </ParcelIDInfo>
    </Parcels>
  </InterchangeIDInfo>
</ArrayOfInterchangeIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
