[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Upload X12 or EDIFACT Parcel to OutBox using GZip compression. 

```C#
 public int ParcelUploadGZip(string SessionID, 
                         string FileName, 
                         int Bytes, 
                         [XmlElementAttribute(DataType="base64Binary")] byte[] Content)
```

***

## Parameters:

  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [FileName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#filename) - String
  * [Bytes](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#bytes) - Integer
  * [Content](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#content) - byte[]

***

## Returns

   ParcelID - The value assigned to a specific Parcel Record - Integer

***

## Remarks

This method allows Parcels to be directly uploaded to ECGrid through the ECGridOS interface using GZip compression. Other communication channels are available such as FTP or AS2.

The content must be X12 or EDIFACT in order to be processed and routed by ECGrid. To send without GZip compression, use [ParcelUpload()](https://github.com/LorenData/ECGridOS_API/wiki/ParcelUpload). To send non-EDI data, use [ParcelUploadEx()](https://github.com/LorenData/ECGridOS_API/wiki/ParcelUploadEx).

FileName must be a valid Windows filename, invalid FileNames will generate SOAP Exception.

Bytes must equal the Content length, or a SOAP Exception will be raised.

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
            string FilePath = @"C:\EDI\X12_856.edi";
            FileInfo X12FileInfo = new FileInfo(FilePath);
            string FileName = X12FileInfo.Name;
            byte[] ContentFromFile = File.ReadAllBytes(FilePath);

            using (FileStream fs = new FileStream(FilePath,FileMode.Open))
            {
                using (var memoryStream = new MemoryStream())
                {
                    fs.CopyTo(memoryStream);
                    ContentFromFile = memoryStream.ToArray();
                }
            }

            // Compress using GZIP
            byte[] compressedContent;
            using (MemoryStream memory = new MemoryStream())
            {
                using (GZipStream gzip = new GZipStream(memory, CompressionMode.Compress, true))
                {
                    gzip.Write(ContentFromFile, 0, ContentFromFile.Length);
                }
                compressedContent = memory.ToArray();
            }

            /* .Net will Auto Convert byte[] to Base64 on Transport. 
               Below is the explicit Conversion for your reference

            string Base64FileString = Convert.ToBase64String(ContentFromFile);
            byte[] ContentBase64EncodedBytes = Convert.FromBase64String(Base64FileString);
            */

            int ParcelUploadResults = ECGrid.ParcelUploadGZip(SessionID, FileName, compressedContent.Length, compressedContent);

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
SOAPAction: "http://ecgridos.net/ParcelUploadGZip"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelUploadGZip xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <FileName>string</FileName>
      <Bytes>int</Bytes>
      <Content>base64Binary</Content>
    </ParcelUploadGZip>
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
    <ParcelUploadGZipResponse xmlns="http://ecgridos.net/">
      <ParcelUploadGZipResult>int</ParcelUploadGZipResult>
    </ParcelUploadGZipResponse>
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
    <ParcelUploadGZip xmlns="http://ecgridos.net/">
      <SessionID>string</SessionID>
      <FileName>string</FileName>
      <Bytes>int</Bytes>
      <Content>base64Binary</Content>
    </ParcelUploadGZip>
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
    <ParcelUploadGZipResponse xmlns="http://ecgridos.net/">
      <ParcelUploadGZipResult>int</ParcelUploadGZipResult>
    </ParcelUploadGZipResponse>
  </soap12:Body>
</soap12:Envelope>
```

***

## HTTP GET

The following is a sample HTTP GET request and response. The placeholders shown need to be replaced with actual values.

```HTTP
GET /v3.2/prod/ecgridos.asmx/ParcelUploadGZip?SessionID=string&FileName=string&Bytes=string&Content=string&Content=string HTTP/1.1
Host: ecgridos.net
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="http://ecgridos.net/">int</int>
```

***

## HTTP POST

The following is a sample HTTP POST request and response. The placeholders shown need to be replaced with actual values.

```HTTP
POST /v3.2/prod/ecgridos.asmx/ParcelUploadGZip HTTP/1.1
Host: ecgridos.net
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&FileName=string&Bytes=string&Content=string&Content=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<int xmlns="http://ecgridos.net/">int</int>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
