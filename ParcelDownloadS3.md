[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Download Parcel from InBox or Archive.

```C#
  public string ParcelDownloadS3(string SessionID,
                                 long ParcelID,
                                 string AccessKey,
                                 string SecretKey,
                                 string Bucket,
                                 string Prefix,
                                 string Region)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [ParcelID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#parcelid) - Long
  * [AccessKey](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#accesskey) - string
  * [SecretKey](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#secretkey) - string
  * [Bucket](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#bucket) - string
  * [Prefix](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#prefix) - string
  * [Region](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#region) - string

***

## Returns

   string

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/ParcelDownloadS3"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ParcelDownloadS3 xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
      <AccessKey>string</AccessKey>
      <SecretKey>string</SecretKey>
      <Bucket>string</Bucket>
      <Prefix>string</Prefix>
      <Region>string</Region>
    </ParcelDownloadS3>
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
    <ParcelDownloadS3Response xmlns="https://os.ecgrid.io/">
      <ParcelDownloadS3Result>string</ParcelDownloadS3Result>
    </ParcelDownloadS3Response>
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
    <ParcelDownloadS3 xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <ParcelID>long</ParcelID>
      <AccessKey>string</AccessKey>
      <SecretKey>string</SecretKey>
      <Bucket>string</Bucket>
      <Prefix>string</Prefix>
      <Region>string</Region>
    </ParcelDownloadS3>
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
    <ParcelDownloadS3Response xmlns="https://os.ecgrid.io/">
      <ParcelDownloadS3Result>string</ParcelDownloadS3Result>
    </ParcelDownloadS3Response>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/ParcelDownloadS3?SessionID=string&ParcelID=string&AccessKey=string&SecretKey=string&Bucket=string&Prefix=string&Region=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<string xmlns="https://os.ecgrid.io/">string</string>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/ParcelDownloadS3 HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&ParcelID=string&AccessKey=string&SecretKey=string&Bucket=string&Prefix=string&Region=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<string xmlns="https://os.ecgrid.io/">string</string>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
