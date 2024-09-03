[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

List the system generated Notes for a Parcel.

```C#
  public ParcelNote[] ParcelNoteList(string SessionID,
                                     long ParcelID)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#parcelid) - Long

***

## Returns

   [ParcelNote[]](https://github.com/LorenData/ECGridOS_API/wiki/ParcelNote)

***

## Remarks

When an exception occurs in the processing of a Parcel, a note is entered into the system automatically or by ECGrid NetOps. This method is helpful in diagnosing OutBox errors.

Most Parcels will not have any Notes associated with them. See [ParcelManifest()](https://github.com/LorenData/ECGridOS_API/wiki/ParcelManifest) for normal processing information.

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

            ECGridService.ParcelNote[] ParcelNoteResults = ECGrid.ParcelNoteList(SessionID, ParcelID);

            foreach (var ParcelNote in ParcelNoteResults)
            {
                Console.WriteLine(ParcelNote.StatusCode);
                Console.WriteLine(ParcelNote.Note);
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
SOAPAction: "https://os.ecgrid.io/ParcelNoteList"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelNoteList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
    </ParcelNoteList>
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
    <ParcelNoteListResponse xmlns="https://os.ecgrid.io/">
      <ParcelNoteListResult>
        <ParcelNote>
          <ParcelID>long</ParcelID>
          <ParcelNoteID>int</ParcelNoteID>
          <InterchangeID>long</InterchangeID>
          <NoteDate>dateTime</NoteDate>
          <StatusCode>string</StatusCode>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <Note>string</Note>
        </ParcelNote>
        <ParcelNote>
          <ParcelID>long</ParcelID>
          <ParcelNoteID>int</ParcelNoteID>
          <InterchangeID>long</InterchangeID>
          <NoteDate>dateTime</NoteDate>
          <StatusCode>string</StatusCode>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <Note>string</Note>
        </ParcelNote>
      </ParcelNoteListResult>
    </ParcelNoteListResponse>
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
    <ParcelNoteList xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
    </ParcelNoteList>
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
    <ParcelNoteListResponse xmlns="https://os.ecgrid.io/">
      <ParcelNoteListResult>
        <ParcelNote>
          <ParcelID>long</ParcelID>
          <ParcelNoteID>int</ParcelNoteID>
          <InterchangeID>long</InterchangeID>
          <NoteDate>dateTime</NoteDate>
          <StatusCode>string</StatusCode>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <Note>string</Note>
        </ParcelNote>
        <ParcelNote>
          <ParcelID>long</ParcelID>
          <ParcelNoteID>int</ParcelNoteID>
          <InterchangeID>long</InterchangeID>
          <NoteDate>dateTime</NoteDate>
          <StatusCode>string</StatusCode>
          <PostedBy>string</PostedBy>
          <UserID>int</UserID>
          <Note>string</Note>
        </ParcelNote>
      </ParcelNoteListResult>
    </ParcelNoteListResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ParcelNoteList?SessionID=string&ParcelID=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<ArrayOfParcelNote xmlns="https://os.ecgrid.io/">
  <ParcelNote>
    <ParcelID>long</ParcelID>
    <ParcelNoteID>int</ParcelNoteID>
    <InterchangeID>long</InterchangeID>
    <NoteDate>dateTime</NoteDate>
    <StatusCode>string</StatusCode>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <Note>string</Note>
  </ParcelNote>
  <ParcelNote>
    <ParcelID>long</ParcelID>
    <ParcelNoteID>int</ParcelNoteID>
    <InterchangeID>long</InterchangeID>
    <NoteDate>dateTime</NoteDate>
    <StatusCode>string</StatusCode>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <Note>string</Note>
  </ParcelNote>
</ArrayOfParcelNote>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ParcelNoteList HTTP/1.1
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
<ArrayOfParcelNote xmlns="https://os.ecgrid.io/">
  <ParcelNote>
    <ParcelID>long</ParcelID>
    <ParcelNoteID>int</ParcelNoteID>
    <InterchangeID>long</InterchangeID>
    <NoteDate>dateTime</NoteDate>
    <StatusCode>string</StatusCode>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <Note>string</Note>
  </ParcelNote>
  <ParcelNote>
    <ParcelID>long</ParcelID>
    <ParcelNoteID>int</ParcelNoteID>
    <InterchangeID>long</InterchangeID>
    <NoteDate>dateTime</NoteDate>
    <StatusCode>string</StatusCode>
    <PostedBy>string</PostedBy>
    <UserID>int</UserID>
    <Note>string</Note>
  </ParcelNote>
</ArrayOfParcelNote>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
