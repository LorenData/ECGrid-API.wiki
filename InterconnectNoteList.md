[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Notes for an Interconnect.

```C#
  public InterconnectNote[] InterconnectNoteList(string SessionID,
                                                 int InterconnectID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [InterconnectID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#interconnectid) - Integer

***

## Returns

   [InterconnectNote[]](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectNote-Class)

***

## Remarks

A list of notes associated with the Interconnect Request. Notes can be appended to Interconnect Requests directly by [InterconnectNote()](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectNote), [InterconnectUpdate()](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectUpdate) and [InterconnectCancel()](https://github.com/LorenData/ECGridOS_API/wiki/InterconnectCancel).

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

            ECGridService.InterconnectNote[] InterconnectNoteArray = ECGrid.InterconnectNoteList(SessionID, InterconnectID);

            foreach (var InterconnectNote in InterconnectNoteArray)
            {
                Console.WriteLine(InterconnectNote.InterconnectNoteID);
                Console.WriteLine(InterconnectNote.Note);
                Console.WriteLine(InterconnectNote.Status);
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
SOAPAction: "https://os.ecgrid.io/InterconnectNoteList"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InterconnectNoteList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <InterconnectID>int</InterconnectID>
    </InterconnectNoteList>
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
    <InterconnectNoteListResponse xmlns="https://os.ecgrid.io/">
      <InterconnectNoteListResult>
        <InterconnectNote>
          <InterconnectID>int</InterconnectID>
          <InterconnectNoteID>int</InterconnectNoteID>
          <NoteDate>dateTime</NoteDate>
          <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <MailTo>string</MailTo>
          <Note>string</Note>
          <Attachment>
            <FileName>string</FileName>
            <Content>base64Binary</Content>
          </Attachment>
        </InterconnectNote>
        <InterconnectNote>
          <InterconnectID>int</InterconnectID>
          <InterconnectNoteID>int</InterconnectNoteID>
          <NoteDate>dateTime</NoteDate>
          <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <MailTo>string</MailTo>
          <Note>string</Note>
          <Attachment>
            <FileName>string</FileName>
            <Content>base64Binary</Content>
          </Attachment>
        </InterconnectNote>
      </InterconnectNoteListResult>
    </InterconnectNoteListResponse>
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
    <InterconnectNoteList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <InterconnectID>int</InterconnectID>
    </InterconnectNoteList>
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
    <InterconnectNoteListResponse xmlns="https://os.ecgrid.io/">
      <InterconnectNoteListResult>
        <InterconnectNote>
          <InterconnectID>int</InterconnectID>
          <InterconnectNoteID>int</InterconnectNoteID>
          <NoteDate>dateTime</NoteDate>
          <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <MailTo>string</MailTo>
          <Note>string</Note>
          <Attachment>
            <FileName>string</FileName>
            <Content>base64Binary</Content>
          </Attachment>
        </InterconnectNote>
        <InterconnectNote>
          <InterconnectID>int</InterconnectID>
          <InterconnectNoteID>int</InterconnectNoteID>
          <NoteDate>dateTime</NoteDate>
          <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <MailTo>string</MailTo>
          <Note>string</Note>
          <Attachment>
            <FileName>string</FileName>
            <Content>base64Binary</Content>
          </Attachment>
        </InterconnectNote>
      </InterconnectNoteListResult>
    </InterconnectNoteListResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/InterconnectNoteList?SessionID=string&InterconnectID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfInterconnectNote xmlns="https://os.ecgrid.io/">
  <InterconnectNote>
    <InterconnectID>int</InterconnectID>
    <InterconnectNoteID>int</InterconnectNoteID>
    <NoteDate>dateTime</NoteDate>
    <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <MailTo>string</MailTo>
    <Note>string</Note>
    <Attachment>
      <FileName>string</FileName>
      <Content>base64Binary</Content>
    </Attachment>
  </InterconnectNote>
  <InterconnectNote>
    <InterconnectID>int</InterconnectID>
    <InterconnectNoteID>int</InterconnectNoteID>
    <NoteDate>dateTime</NoteDate>
    <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <MailTo>string</MailTo>
    <Note>string</Note>
    <Attachment>
      <FileName>string</FileName>
      <Content>base64Binary</Content>
    </Attachment>
  </InterconnectNote>
</ArrayOfInterconnectNote>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/InterconnectNoteList HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&InterconnectID=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfInterconnectNote xmlns="https://os.ecgrid.io/">
  <InterconnectNote>
    <InterconnectID>int</InterconnectID>
    <InterconnectNoteID>int</InterconnectNoteID>
    <NoteDate>dateTime</NoteDate>
    <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <MailTo>string</MailTo>
    <Note>string</Note>
    <Attachment>
      <FileName>string</FileName>
      <Content>base64Binary</Content>
    </Attachment>
  </InterconnectNote>
  <InterconnectNote>
    <InterconnectID>int</InterconnectID>
    <InterconnectNoteID>int</InterconnectNoteID>
    <NoteDate>dateTime</NoteDate>
    <Status>Pending or Completed or Canceled or Delayed or Problem or AuthorizationRequired or NoStatusChange</Status>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <MailTo>string</MailTo>
    <Note>string</Note>
    <Attachment>
      <FileName>string</FileName>
      <Content>base64Binary</Content>
    </Attachment>
  </InterconnectNote>
</ArrayOfInterconnectNote>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
