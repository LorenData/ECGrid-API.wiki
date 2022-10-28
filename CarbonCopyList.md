[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

List of Carbon Copy configurations for the Session Network/Mailbox.

```C#
  public CarbonCopyIDInfo[] CarbonCopyList(string SessionID,
                                           int ECGridIDFrom,
                                           int ECGridIDTo,
                                           boolean ShowInactive)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [ECGridIDFrom](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididfrom) - Integer
  * [ECGridIDTo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgrididto) - Integer
  * [ShowInactive](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#showinactive) - Boolean

***

## Returns

   [CarbonCopyIDInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/CarbonCopyIDInfo)

***

## Remarks

A list of Carbon Copies for the Session Network/Mailbox.

It may be filtered by Original Sender and or Original Receiver. To list all Carbon Copies for a specific Original Sender, set ECGridIDTo to zero (0). To list all Carbon Copies for a specific Original Receiver, set ECGridIDFrom to zero (0).

To list Carbon Copies for a specified Network/Mailbox use [CarbonCopyListEx()](https://github.com/LorenData/ECGridOS_API/wiki/CarbonCopyListEx).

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
            int ECGridIDFrom = 12412;
            int ECGridIDTo = 1452;
            bool ShowInactive = true;

            ECGridService.CarbonCopyIDInfo[] CarbonCopyList = ECGrid.CarbonCopyList(SessionID, ECGridIDFrom, ECGridIDTo, ShowInactive);

            foreach (ECGridService.CarbonCopyIDInfo CarbonCopyID in CarbonCopyList)
            {
                Console.WriteLine($"{CarbonCopyID.CarbonCopyID}");
                Console.WriteLine($"{CarbonCopyID.MailboxID}");
                Console.WriteLine($"{CarbonCopyID.Status}");
                Console.WriteLine($"{CarbonCopyID.OriginalFrom.ID}");
            }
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
SOAPAction: "https://os.ecgrid.io/CarbonCopyList"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CarbonCopyList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <ShowInactive>boolean</ShowInactive>
    </CarbonCopyList>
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
    <CarbonCopyListResponse xmlns="https://os.ecgrid.io/">
      <CarbonCopyListResult>
        <CarbonCopyIDInfo>
          <CarbonCopyID>int</CarbonCopyID>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <Created>dateTime</Created>
          <Modified>dateTime</Modified>
          <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
          <OriginalFrom>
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
            <Config xsi:nil="true" />
          </OriginalFrom>
          <OriginalTo>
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
            <Config xsi:nil="true" />
          </OriginalTo>
          <CCFrom>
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
            <Config xsi:nil="true" />
          </CCFrom>
          <CCTo>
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
            <Config xsi:nil="true" />
          </CCTo>
          <GSFrom>string</GSFrom>
          <GSTo>string</GSTo>
          <TransactionSet>string</TransactionSet>
        </CarbonCopyIDInfo>
        <CarbonCopyIDInfo>
          <CarbonCopyID>int</CarbonCopyID>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <Created>dateTime</Created>
          <Modified>dateTime</Modified>
          <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
          <OriginalFrom>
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
            <Config xsi:nil="true" />
          </OriginalFrom>
          <OriginalTo>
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
            <Config xsi:nil="true" />
          </OriginalTo>
          <CCFrom>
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
            <Config xsi:nil="true" />
          </CCFrom>
          <CCTo>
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
            <Config xsi:nil="true" />
          </CCTo>
          <GSFrom>string</GSFrom>
          <GSTo>string</GSTo>
          <TransactionSet>string</TransactionSet>
        </CarbonCopyIDInfo>
      </CarbonCopyListResult>
    </CarbonCopyListResponse>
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
    <CarbonCopyList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ECGridIDFrom>int</ECGridIDFrom>
      <ECGridIDTo>int</ECGridIDTo>
      <ShowInactive>boolean</ShowInactive>
    </CarbonCopyList>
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
    <CarbonCopyListResponse xmlns="https://os.ecgrid.io/">
      <CarbonCopyListResult>
        <CarbonCopyIDInfo>
          <CarbonCopyID>int</CarbonCopyID>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <Created>dateTime</Created>
          <Modified>dateTime</Modified>
          <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
          <OriginalFrom>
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
            <Config xsi:nil="true" />
          </OriginalFrom>
          <OriginalTo>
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
            <Config xsi:nil="true" />
          </OriginalTo>
          <CCFrom>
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
            <Config xsi:nil="true" />
          </CCFrom>
          <CCTo>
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
            <Config xsi:nil="true" />
          </CCTo>
          <GSFrom>string</GSFrom>
          <GSTo>string</GSTo>
          <TransactionSet>string</TransactionSet>
        </CarbonCopyIDInfo>
        <CarbonCopyIDInfo>
          <CarbonCopyID>int</CarbonCopyID>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <Created>dateTime</Created>
          <Modified>dateTime</Modified>
          <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
          <OriginalFrom>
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
            <Config xsi:nil="true" />
          </OriginalFrom>
          <OriginalTo>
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
            <Config xsi:nil="true" />
          </OriginalTo>
          <CCFrom>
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
            <Config xsi:nil="true" />
          </CCFrom>
          <CCTo>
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
            <Config xsi:nil="true" />
          </CCTo>
          <GSFrom>string</GSFrom>
          <GSTo>string</GSTo>
          <TransactionSet>string</TransactionSet>
        </CarbonCopyIDInfo>
      </CarbonCopyListResult>
    </CarbonCopyListResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/CarbonCopyList?SessionID=string&ECGridIDFrom=string&ECGridIDTo=string&ShowInactive=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfCarbonCopyIDInfo xmlns="https://os.ecgrid.io/">
  <CarbonCopyIDInfo>
    <CarbonCopyID>int</CarbonCopyID>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <Created>dateTime</Created>
    <Modified>dateTime</Modified>
    <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    <OriginalFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalFrom>
    <OriginalTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalTo>
    <CCFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCFrom>
    <CCTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCTo>
    <GSFrom>string</GSFrom>
    <GSTo>string</GSTo>
    <TransactionSet>string</TransactionSet>
  </CarbonCopyIDInfo>
  <CarbonCopyIDInfo>
    <CarbonCopyID>int</CarbonCopyID>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <Created>dateTime</Created>
    <Modified>dateTime</Modified>
    <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    <OriginalFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalFrom>
    <OriginalTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalTo>
    <CCFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCFrom>
    <CCTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCTo>
    <GSFrom>string</GSFrom>
    <GSTo>string</GSTo>
    <TransactionSet>string</TransactionSet>
  </CarbonCopyIDInfo>
</ArrayOfCarbonCopyIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/CarbonCopyList HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&ECGridIDFrom=string&ECGridIDTo=string&ShowInactive=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfCarbonCopyIDInfo xmlns="https://os.ecgrid.io/">
  <CarbonCopyIDInfo>
    <CarbonCopyID>int</CarbonCopyID>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <Created>dateTime</Created>
    <Modified>dateTime</Modified>
    <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    <OriginalFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalFrom>
    <OriginalTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalTo>
    <CCFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCFrom>
    <CCTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCTo>
    <GSFrom>string</GSFrom>
    <GSTo>string</GSTo>
    <TransactionSet>string</TransactionSet>
  </CarbonCopyIDInfo>
  <CarbonCopyIDInfo>
    <CarbonCopyID>int</CarbonCopyID>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <Created>dateTime</Created>
    <Modified>dateTime</Modified>
    <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    <OriginalFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalFrom>
    <OriginalTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </OriginalTo>
    <CCFrom>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCFrom>
    <CCTo>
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
      <Config>
        <InBoxTimeout>short</InBoxTimeout>
        <SegTerm>unsignedByte</SegTerm>
        <ElmSep>unsignedByte</ElmSep>
        <SubElmSep>unsignedByte</SubElmSep>
        <EBCDICFilter>short</EBCDICFilter>
        <FTPasciiFilter>boolean</FTPasciiFilter>
        <LowPassFilter>boolean</LowPassFilter>
        <MailbagPassThrough>boolean</MailbagPassThrough>
        <DeleteOnDownload>boolean</DeleteOnDownload>
        <StripDirectedEnvelope>boolean</StripDirectedEnvelope>
      </Config>
    </CCTo>
    <GSFrom>string</GSFrom>
    <GSTo>string</GSTo>
    <TransactionSet>string</TransactionSet>
  </CarbonCopyIDInfo>
</ArrayOfCarbonCopyIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
