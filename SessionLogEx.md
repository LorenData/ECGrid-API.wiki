[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Get a Session Log for a specified User.

```C#
  public SessionLogInfo[] SessionLogEx(string SessionID,
                                       int UserID,
                                       dateTime StartTime,
                                       dateTime EndTime,
                                       short MaxRecords)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [UserID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#userid) - Integer
  * [StartTime](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#starttime) - System.DateTime
  * [EndTime](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#endtime) - System.DateTime
  * [MaxRecords](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#maxrecords) - Short

***

## Returns

   [SessionLogInfo[]](https://github.com/LorenData/ECGridOS_API/wiki/SessionLogInfo)

***

## Remarks

This is a developer's API and returns information the last "MaxRecords" sessions. MaxRecords is limited to a maximum of 100 sessions.

***

## Code Example

C#
```C#
using System.Xml;
using System.Data;
using System.Web.Services.Protocols;
using ECGridService = <ProjectName>.net.ecgridos;

try
{
    using (ECGridService.ECGridOSAPIv3 ECGrid = new ECGridService.ECGridOSAPIv3())
    {
        try
        {
            string SessionID = "00000000-0000-0000-0000-000000000000";
            int UserID = 2177;
            DateTime StartTime = new DateTime(2017, 09, 01, 10, 00, 00);
            DateTime EndTime = new DateTime(2017, 09, 01, 13, 00, 00);
            short MaxRecords = 10;

            ECGridService.SessionLogInfo[] SessionResults = ECGrid.SessionLogEx(SessionID, UserID, StartTime, EndTime, MaxRecords);

            foreach (ECGridService.SessionLogInfo Session in SessionResults)
            {
                Console.WriteLine(Session.SessionID);
                Console.WriteLine(Session.Events);
                Console.WriteLine(Session.Status);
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
SOAPAction: "https://os.ecgrid.io/SessionLogEx"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <SessionLogEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <UserID>int</UserID>
      <StartTime>dateTime</StartTime>
      <EndTime>dateTime</EndTime>
      <MaxRecords>short</MaxRecords>
    </SessionLogEx>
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
    <SessionLogExResponse xmlns="https://os.ecgrid.io/">
      <SessionLogExResult>
        <SessionLogInfo>
          <SessionID>string</SessionID>
          <StartTime>dateTime</StartTime>
          <EndTime>dateTime</EndTime>
          <Expires>dateTime</Expires>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <UserID>int</UserID>
          <Status>Open or Closed or Expired</Status>
          <Version>string</Version>
          <Events>
            <SessionEvents xsi:nil="true" />
            <SessionEvents xsi:nil="true" />
          </Events>
        </SessionLogInfo>
        <SessionLogInfo>
          <SessionID>string</SessionID>
          <StartTime>dateTime</StartTime>
          <EndTime>dateTime</EndTime>
          <Expires>dateTime</Expires>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <UserID>int</UserID>
          <Status>Open or Closed or Expired</Status>
          <Version>string</Version>
          <Events>
            <SessionEvents xsi:nil="true" />
            <SessionEvents xsi:nil="true" />
          </Events>
        </SessionLogInfo>
      </SessionLogExResult>
    </SessionLogExResponse>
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
    <SessionLogEx xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <UserID>int</UserID>
      <StartTime>dateTime</StartTime>
      <EndTime>dateTime</EndTime>
      <MaxRecords>short</MaxRecords>
    </SessionLogEx>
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
    <SessionLogExResponse xmlns="https://os.ecgrid.io/">
      <SessionLogExResult>
        <SessionLogInfo>
          <SessionID>string</SessionID>
          <StartTime>dateTime</StartTime>
          <EndTime>dateTime</EndTime>
          <Expires>dateTime</Expires>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <UserID>int</UserID>
          <Status>Open or Closed or Expired</Status>
          <Version>string</Version>
          <Events>
            <SessionEvents xsi:nil="true" />
            <SessionEvents xsi:nil="true" />
          </Events>
        </SessionLogInfo>
        <SessionLogInfo>
          <SessionID>string</SessionID>
          <StartTime>dateTime</StartTime>
          <EndTime>dateTime</EndTime>
          <Expires>dateTime</Expires>
          <NetworkID>int</NetworkID>
          <MailboxID>int</MailboxID>
          <UserID>int</UserID>
          <Status>Open or Closed or Expired</Status>
          <Version>string</Version>
          <Events>
            <SessionEvents xsi:nil="true" />
            <SessionEvents xsi:nil="true" />
          </Events>
        </SessionLogInfo>
      </SessionLogExResult>
    </SessionLogExResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/SessionLogEx?SessionID=string&UserID=string&StartTime=string&EndTime=string&MaxRecords=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfSessionLogInfo xmlns="https://os.ecgrid.io/">
  <SessionLogInfo>
    <SessionID>string</SessionID>
    <StartTime>dateTime</StartTime>
    <EndTime>dateTime</EndTime>
    <Expires>dateTime</Expires>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <UserID>int</UserID>
    <Status>Open or Closed or Expired</Status>
    <Version>string</Version>
    <Events>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
    </Events>
  </SessionLogInfo>
  <SessionLogInfo>
    <SessionID>string</SessionID>
    <StartTime>dateTime</StartTime>
    <EndTime>dateTime</EndTime>
    <Expires>dateTime</Expires>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <UserID>int</UserID>
    <Status>Open or Closed or Expired</Status>
    <Version>string</Version>
    <Events>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
    </Events>
  </SessionLogInfo>
</ArrayOfSessionLogInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/SessionLogEx HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&UserID=string&StartTime=string&EndTime=string&MaxRecords=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfSessionLogInfo xmlns="https://os.ecgrid.io/">
  <SessionLogInfo>
    <SessionID>string</SessionID>
    <StartTime>dateTime</StartTime>
    <EndTime>dateTime</EndTime>
    <Expires>dateTime</Expires>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <UserID>int</UserID>
    <Status>Open or Closed or Expired</Status>
    <Version>string</Version>
    <Events>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
    </Events>
  </SessionLogInfo>
  <SessionLogInfo>
    <SessionID>string</SessionID>
    <StartTime>dateTime</StartTime>
    <EndTime>dateTime</EndTime>
    <Expires>dateTime</Expires>
    <NetworkID>int</NetworkID>
    <MailboxID>int</MailboxID>
    <UserID>int</UserID>
    <Status>Open or Closed or Expired</Status>
    <Version>string</Version>
    <Events>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
      <SessionEvents>
        <APICall>GenerateAPIKey or Login or Logout or ChangePassword or WhoAmI or UserAdd or UserAddEx or UserInfo or UserUpdate or UserActivate or UserSuspend or UserTerminate or UserReset or UserList or UserListEx or UserPassword or SessionLog or SessionLogEx or SessionLogCurrent or KeySave or KeyGet or KeyList or KeyRemove or UserSetNetworkMailbox or UserSetAuthLevel or UserListLockedOut or UserListLockedOutEx or UserResetAll or SetLocalTime or TerminateAPIKey or GeneratePassword or UserSendSMS or UserGetAPIKey or UserInfoByLogin or StatusList or UserSetMaxSessions or NetworkInfo or NetworkList or NetworkStatusSummary or NetworkOutageList or NetworkStart or NetworkStop or NetworkRestart or NetworkAdd or NetworkOwnerContact or NetworkErrorsContact or NetworkInterconnectsContact or NetworkNoticesContact or NetworkBillingContact or NetworkReportsContact or NetworkSetContact or NetworkGetContact or NetworkSetWebsite or NetworkSetStatus or NetworkInfoWithLog or NetworkBackupAllConfigs or NetworkX12Delimiters or NetworkCheckIn or NetworkRootDeleteOnDownload or NetworkUpdate or NetworkPause or MailboxAdd or MailboxAddEx or MailboxActivate or MailboxSuspend or MailboxTerminate or MailboxInfo or MailboxName or MailboxErrorsContact or MailboxInterconnectsContact or MailboxNoticesContact or MailboxX12Delimiters or MailboxInBoxTimeout or MailboxList or MailboxListEx or MailboxOwnerContact or MailboxManaged or MailboxDescription or MailboxUse or MailboxSetContact or MailboxDeleteOnDownload or TPAdd or TPAddVAN or TPAddEx or TPMove or TPMoveEx or TPUpdateDescription or TPActivate or TPSuspend or TPTerminate or TPInfo or TPSearch or TPSearchEx or TPList or TPListEx or TPFind or TPFindEx or TPDataEMail or TPSetMailboxDefault or TPGetMailboxDefault or TPEMailX400Format or TPMoveMailbox or TPSetRoutingGroup or TPListExPaged or TPListByOwner or TPSetOwner or InterconnectAdd or InterconnectUpdate or InterconnectNote or InterconnectCancel or InterconnectInfo or InterconnectNoteList or InterconnectListByECGridID or InterconnectListByStatus or InterconnectListByStatusEx or InterconnectAssignNetOps or InterconnectCount or InterconnectCountEx or InterconnectInfoGUID or MigrationAdd or MigrationAddEx or MigrationSendRequest or MigrationUpdate or MigrationStatus or MigrationInfo or MigrationList or MigrationListEx or MigrationECGridIDAdd or MigrationECGridIDRemove or MigrationECGridIDStatus or MigrationECGridIDNote or CarbonCopyAdd or CarbonCopyAddEx or CarbonCopyActivate or CarbonCopySuspend or CarbonCopyTerminate or CarbonCopyInfo or CarbonCopyList or CarbonCopyListEx or ParcelInBox or ParcelInBoxEx or ParcelDownload or ParcelDownloadInner or ParcelDownloadConfirm or ParcelUpload or ParcelUploadExA or ParcelInfo or ParcelMainfest or ParcelInterchangeManifest or ParcelNoteList or ParcelInBoxArchive or ParcelInBoxArchiveEx or ParcelOutBoxArchive or ParcelOutBoxArchiveEx or ParcelOutBoxError or ParcelOutBoxErrorEx or InterchangeInBox or InterchangeInBoxEx or InterchangeOutBox or InterchangeOutBoxEx or InterchangeHeaderInfo or ParcelDownloadReset or InterchangeOutBoxNoRoute or InterchangeOutBoxNoRouteEx or ParcelUploadGZip or InterchangeInfo or InterchangeResend or ParcelUploadGZipEx or ParcelUploadEx or ParcelSetMailbagControlID or ParcelUpdateStatus or ParcelUpdateLocalStatus or ParcelUploadMft or ParcelUploadDirectedGZip or ParcelDownloadConfirmPendingAck or InterchangeHeaderInfoB or ParcelDownloadGZip or ParcelDownloadCancel or ParcelTest or InterchangeManifest or ParcelOutBoxInProcess or ParcelOutBoxInProcessEx or ParcelResend or InterchangeCancel or ParcelAcknowledgmentNote or InterchangeOutBoxPending or InterchangeOutBoxPendingEx or InterchangeInBoxPending or InterchangeInBoxPendingEx or InterchangeInBoxArchive or InterchangeInBoxArchiveEx or InterchangeOutBoxArchive or InterchangeOutBoxArchiveEx or ParcelInBoxArchiveDescEx or ParcelOutBoxArchiveDescEx or ParcelArchive or ParcelArchivePending or InterchangeArchive or InterchangeArchivePending or ParcelDownloadS3 or ParcelInBoxExShort or ParcelInBoxArchiveExShort or ParcelOutBoxArchiveExShort or InterchangeInBoxBlocked or InterchangeInBoxBlockedEx or InterchangeOutBoxBlocked or InterchangeOutBoxBlockedEx or ParcelFindMailbagControlID or ParcelUploadA or ParcelUploadMftA or ParcelDownloadA or ParcelDownloadNoUpdate or ParcelDownloadNoUpdateA or ParcelUploadExAdmin or ParcelUploadMftAdmin or ParcelFindMailbagControlIDTo or InterchangeCarbonCopy or CallBackAdd or CallBackActivate or CallBackSuspend or CallBackTerminate or CallBackList or CallBackListEx or CallBackEventList or CallBackEventListEx or CallBackInvoke or CallBackTest or CallBackPendingList or CallBackPendingListEx or CallBackQueueInfo or CallBackEventInfo or CallBackAddEx or CallBackFailedList or CallBackFailedListEx or CallBackEventSetStatus or CallBackPendingListExA or ReportMonthly or ReportMonthlyEx or ReportTrafficStats or ReportTrafficStatsEx or ReportInstantStats or ReportInstantStatsEx or ReportMailboxStats or ReportMailboxStatsEx or ReportInterchangeStats or ReportInterchangeStatsEx or ReportAdHoc or ReportTagVerifyJson or ReportMailboxInterchangeStats or ReportMailboxInterchangeStatsEx or AS2Add or AS2Update or AS2Activate or AS2Suspend or AS2Terminate or AS2CertAddPublic or AS2CertAddPrivate or AS2CertTerminate or AS2Find or AS2List or AS2ListEx or AS2Info or AS2CertCreatePrivate or AS2Pair or AS2DefaultMailbox or AS2SetPair or AS2SetStatus or AS2CertRenewPrivate or AS2PairTest or AS2CertsExpiring or GISBAdd or GISBUpdate or GISBActivate or GISBSuspend or GISBTerminate or GISBKeyAdd or GISBKeyTerminate or GISBFind or GISBList or GISBListEx or GISBInfo or CertificateAddPublic or CertificateAddPrivate or CertificateCreatePrivate or CertificateSetUsageDates or CertificateTerminate or CertificateAddPublicA or CertificateAddPrivateA or CertificateRenewPrivate or CommAdd or CommUpdate or CommSetStatus or CommFind or CommList or CommListEx or CommInfo or CommPair or CommSetPair or CommDefaultMailbox or ContractInfo or ContractList or ContractListEx or ContractAdd or ContractActivate or ContractSuspend or ContractTerminate or ContractExpiring or ContractSet or ContractSetEx or PricelistInfo or PricelistAdd or PricelistLineAdd or PricelistLineDelete or InvoiceCreate or InvoiceInfo or InvoiceList or InvoiceSetStatus or InvoiceCalculateLineItem or RouterInProcessPending or RouterInProcess or RouterToProcess or RouterOutProcess or RouterReprocessInterchange or RouterAlternateDirectoryDateGet or RouterAlternateDirectoryDateSet or RouterInterchangeSuspended or RouterSyncToParcel or GatewayOutProcess</APICall>
        <Date>dateTime</Date>
        <Milliseconds>int</Milliseconds>
        <ip>string</ip>
        <ReturnCode>Unknown or Success or SessionTimeout or AccessDenied or NotFound or InvalidID or Duplicate or IDExistsOnNetwork or InvalidDataType or InvalidDataLength or DataError or SQLError or InternalError</ReturnCode>
        <Comment>string</Comment>
      </SessionEvents>
    </Events>
  </SessionLogInfo>
</ArrayOfSessionLogInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
