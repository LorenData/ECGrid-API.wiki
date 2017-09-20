[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Update Status of an Interconnect Request.

_\*\*\* Requires NetOps authorization \*\*\*_

```C#
 public bool InterconnectUpdate(string SessionID, 
                                int InterconnectID, 
                                StatusInterconnect Status, 
                                AuthLevel AuthLevel, 
                                string Note, 
                                eMailTo EMailTo, 
                                string OtherEMailAddress)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [InterconnectID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interconnectid) - Integer
  * [Status](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#statusinterconnect) - Short
  * [AuthLevel](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#authlevel) - AuthLevel
  * [Note](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#note) - String
  * [eMailTo](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#emailto) - Short
  * [OtherEMailAddress](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#otheremailaddress) - String

***

## Returns

   True if successful, false on failure. - Boolean

***

## Remarks

_\*\*\* Requires NetOps authorization \*\*\*_

This method allows ECGrid NetOps to manage an Interconnect that is not immediately confirmed. To monitor the status of an Interconnect Request use [InterconnectInfo()](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectInfo) and [InterconnectNoteList()](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectNoteList).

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
            int InterconnectID = 44446786;
            string Note = "New Information";
            string OtherEMailAddress = "person2domain.com";

            bool InterconnectNoteUpdateResult = ECGrid.InterconnectUpdate(SessionID, InterconnectID, ECGridService.StatusInterconnect.Delayed, ECGridService.AuthLevel.MailboxUser, Note, ECGridService.eMailTo.NetworkAndOther, OtherEMailAddress);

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

The following is a sample SOAP 1.1 request and response. The placeholders shown need to be replaced with actual values.

```XML
POST /v3.2/prod/ecgridos.asmx HTTP/1.1
Host: ecgridos.net
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://ecgridos.net/InterconnectUpdate"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterconnectUpdate xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <InterconnectID>int</InterconnectID>
      <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
      <Note>string</Note>
      <EMailTo>NoEMail or Requestor or Network or RequestorAndNetwork or Other or RequestorAndOther or NetworkAndOther or EMailAll</EMailTo>
      <OtherEMailAddress>string</OtherEMailAddress>
    </InterconnectUpdate>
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
    <InterconnectUpdateResponse xmlns="http://ecgridos.net/">
      <InterconnectUpdateResult>boolean</InterconnectUpdateResult>
    </InterconnectUpdateResponse>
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
    <InterconnectUpdate xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <InterconnectID>int</InterconnectID>
      <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
      <AuthLevel>NoChange or Root or TechOps or NetOps or NetworkAdmin or NetworkUser or MailboxAdmin or MailboxUser or TPUser or General</AuthLevel>
      <Note>string</Note>
      <EMailTo>NoEMail or Requestor or Network or RequestorAndNetwork or Other or RequestorAndOther or NetworkAndOther or EMailAll</EMailTo>
      <OtherEMailAddress>string</OtherEMailAddress>
    </InterconnectUpdate>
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
    <InterconnectUpdateResponse xmlns="http://ecgridos.net/">
      <InterconnectUpdateResult>boolean</InterconnectUpdateResult>
    </InterconnectUpdateResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/InterconnectUpdate?SessionID=string&InterconnectID=string&Status=string&AuthLevel=string&Note=string&EMailTo=string&OtherEMailAddress=string HTTP/1.1
Host: ecgridos.net
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="http://ecgridos.net/">boolean</boolean>
```

***

## HTTP POST

The following is a sample HTTP POST request and response. The placeholders shown need to be replaced with actual values.

```HTTP
POST /v3.2/prod/ecgridos.asmx/InterconnectUpdate HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&InterconnectID=string&Status=string&AuthLevel=string&Note=string&EMailTo=string&OtherEMailAddress=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<boolean xmlns="http://ecgridos.net/">boolean</boolean>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
