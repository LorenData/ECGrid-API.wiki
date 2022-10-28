[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Add a new Communication Connection.

```C#
  public int CommAdd(string SessionID,
                     int NetworkID,
                     int MailboxID,
                     NetworkGatewayCommChannel CommType,
                     int OwnerUserID,
                     boolean ECGridHosted,
                     string Identifier,
                     string URL,
                     string Version,
                     boolean SignData,
                     boolean EncryptData,
                     boolean CompressData,
                     ReceiptType ReceiptType,
                     HTTPAuthType HTTPAuthentication,
                     string HTTPUser,
                     string HTTPPassword,
                     UseType UseType,
                     dateTime BeginUsage,
                     dateTime EndUsage,
                     Status Status)
```

***

## Parameters
  * [SessionID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#sessionid) - String - GUID
  * [NetworkID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#networkid) - Integer
  * [MailboxID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#mailboxid) - Integer
  * [CommType](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#commtype) - NetworkGatewayCommChannel
  * [OwnerUserID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#owneruserid) - Integer
  * [ECGridHosted](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#ecgridhosted) - Boolean
  * [Identifier](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#identifier) - string
  * [URL](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#url) - String
  * [Version](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#version) - string
  * [SignData](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#signdata) - Boolean
  * [EncryptData](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#encryptdata) - Boolean
  * [CompressData](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#compressdata) - Boolean
  * [ReceiptType](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#receipttype) - ReceiptType
  * [HTTPAuthentication](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#httpauthentication) - HTTPAuthType
  * [HTTPUser](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#httpuser) - String
  * [HTTPPassword](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#httppassword) - String
  * [UseType](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#usetype) - UseType
  * [BeginUsage](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#beginusage) - System.DateTime
  * [EndUsage](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#endusage) - System.DateTime
  * [Status](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#status) - NetworkStatus

***

## Returns

   int

***

## SOAP 1.1

The following is a sample SOAP 1.1 request and response.  The placeholders shown need to be replaced with actual values.

```XML
POST /v4.1/prod/ECGridOS.asmx HTTP/1.1
Host: os.ecgrid.io
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "https://os.ecgrid.io/CommAdd"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CommAdd xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <CommType>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</CommType>
      <OwnerUserID>int</OwnerUserID>
      <ECGridHosted>boolean</ECGridHosted>
      <Identifier>string</Identifier>
      <URL>string</URL>
      <Version>string</Version>
      <SignData>boolean</SignData>
      <EncryptData>boolean</EncryptData>
      <CompressData>boolean</CompressData>
      <ReceiptType>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</ReceiptType>
      <HTTPAuthentication>None or Basic or Digest or Certificate</HTTPAuthentication>
      <HTTPUser>string</HTTPUser>
      <HTTPPassword>string</HTTPPassword>
      <UseType>Undefined or Test or Production or TestAndProduction</UseType>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    </CommAdd>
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
    <CommAddResponse xmlns="https://os.ecgrid.io/">
      <CommAddResult>
        <CommID>int</CommID>
        <Type>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</Type>
        <Version>string</Version>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Hosted>boolean</Hosted>
        <Identifier>string</Identifier>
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
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <URL>string</URL>
        <MimeTypeOverride>string</MimeTypeOverride>
        <SignData>boolean</SignData>
        <EncryptData>boolean</EncryptData>
        <CompressData>boolean</CompressData>
        <BeginUsage>dateTime</BeginUsage>
        <EndUsage>dateTime</EndUsage>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <Receipt>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</Receipt>
        <SSLClientAuthentication>boolean</SSLClientAuthentication>
        <HTTPAuthentication>
          <Type>None or Basic or Digest or Certificate</Type>
          <User>string</User>
          <Password>string</Password>
        </HTTPAuthentication>
        <Certificates>
          <Certificate>
            <CertKeyID>int</CertKeyID>
            <PartnerID>string</PartnerID>
            <PartnerURL>string</PartnerURL>
            <Type>X509 or PGP or SSH</Type>
            <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
            <KeyID>string</KeyID>
            <UserID>string</UserID>
            <SecureHashAlgorithm>string</SecureHashAlgorithm>
            <Subject>string</Subject>
            <Issuer>string</Issuer>
            <HasPrivateKey>boolean</HasPrivateKey>
            <PublicCertificate>base64Binary</PublicCertificate>
            <BeginUsage>dateTime</BeginUsage>
            <EndUsage>dateTime</EndUsage>
            <NotBefore>dateTime</NotBefore>
            <NotAfter>dateTime</NotAfter>
            <SerialNumber>string</SerialNumber>
            <Thumbprint>string</Thumbprint>
            <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
            <RootInfo xsi:nil="true" />
            <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
          </Certificate>
          <Certificate>
            <CertKeyID>int</CertKeyID>
            <PartnerID>string</PartnerID>
            <PartnerURL>string</PartnerURL>
            <Type>X509 or PGP or SSH</Type>
            <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
            <KeyID>string</KeyID>
            <UserID>string</UserID>
            <SecureHashAlgorithm>string</SecureHashAlgorithm>
            <Subject>string</Subject>
            <Issuer>string</Issuer>
            <HasPrivateKey>boolean</HasPrivateKey>
            <PublicCertificate>base64Binary</PublicCertificate>
            <BeginUsage>dateTime</BeginUsage>
            <EndUsage>dateTime</EndUsage>
            <NotBefore>dateTime</NotBefore>
            <NotAfter>dateTime</NotAfter>
            <SerialNumber>string</SerialNumber>
            <Thumbprint>string</Thumbprint>
            <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
            <RootInfo xsi:nil="true" />
            <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
          </Certificate>
        </Certificates>
      </CommAddResult>
    </CommAddResponse>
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
    <CommAdd xmlns="https://os.ecgrid.io/">
      <SessionID>string</SessionID>
      <NetworkID>int</NetworkID>
      <MailboxID>int</MailboxID>
      <CommType>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</CommType>
      <OwnerUserID>int</OwnerUserID>
      <ECGridHosted>boolean</ECGridHosted>
      <Identifier>string</Identifier>
      <URL>string</URL>
      <Version>string</Version>
      <SignData>boolean</SignData>
      <EncryptData>boolean</EncryptData>
      <CompressData>boolean</CompressData>
      <ReceiptType>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</ReceiptType>
      <HTTPAuthentication>None or Basic or Digest or Certificate</HTTPAuthentication>
      <HTTPUser>string</HTTPUser>
      <HTTPPassword>string</HTTPPassword>
      <UseType>Undefined or Test or Production or TestAndProduction</UseType>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
    </CommAdd>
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
    <CommAddResponse xmlns="https://os.ecgrid.io/">
      <CommAddResult>
        <CommID>int</CommID>
        <Type>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</Type>
        <Version>string</Version>
        <Created>dateTime</Created>
        <Modified>dateTime</Modified>
        <Hosted>boolean</Hosted>
        <Identifier>string</Identifier>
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
        <NetworkID>int</NetworkID>
        <MailboxID>int</MailboxID>
        <UseType>Undefined or Test or Production or TestAndProduction</UseType>
        <URL>string</URL>
        <MimeTypeOverride>string</MimeTypeOverride>
        <SignData>boolean</SignData>
        <EncryptData>boolean</EncryptData>
        <CompressData>boolean</CompressData>
        <BeginUsage>dateTime</BeginUsage>
        <EndUsage>dateTime</EndUsage>
        <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
        <Receipt>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</Receipt>
        <SSLClientAuthentication>boolean</SSLClientAuthentication>
        <HTTPAuthentication>
          <Type>None or Basic or Digest or Certificate</Type>
          <User>string</User>
          <Password>string</Password>
        </HTTPAuthentication>
        <Certificates>
          <Certificate>
            <CertKeyID>int</CertKeyID>
            <PartnerID>string</PartnerID>
            <PartnerURL>string</PartnerURL>
            <Type>X509 or PGP or SSH</Type>
            <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
            <KeyID>string</KeyID>
            <UserID>string</UserID>
            <SecureHashAlgorithm>string</SecureHashAlgorithm>
            <Subject>string</Subject>
            <Issuer>string</Issuer>
            <HasPrivateKey>boolean</HasPrivateKey>
            <PublicCertificate>base64Binary</PublicCertificate>
            <BeginUsage>dateTime</BeginUsage>
            <EndUsage>dateTime</EndUsage>
            <NotBefore>dateTime</NotBefore>
            <NotAfter>dateTime</NotAfter>
            <SerialNumber>string</SerialNumber>
            <Thumbprint>string</Thumbprint>
            <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
            <RootInfo xsi:nil="true" />
            <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
          </Certificate>
          <Certificate>
            <CertKeyID>int</CertKeyID>
            <PartnerID>string</PartnerID>
            <PartnerURL>string</PartnerURL>
            <Type>X509 or PGP or SSH</Type>
            <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
            <KeyID>string</KeyID>
            <UserID>string</UserID>
            <SecureHashAlgorithm>string</SecureHashAlgorithm>
            <Subject>string</Subject>
            <Issuer>string</Issuer>
            <HasPrivateKey>boolean</HasPrivateKey>
            <PublicCertificate>base64Binary</PublicCertificate>
            <BeginUsage>dateTime</BeginUsage>
            <EndUsage>dateTime</EndUsage>
            <NotBefore>dateTime</NotBefore>
            <NotAfter>dateTime</NotAfter>
            <SerialNumber>string</SerialNumber>
            <Thumbprint>string</Thumbprint>
            <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
            <RootInfo xsi:nil="true" />
            <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
          </Certificate>
        </Certificates>
      </CommAddResult>
    </CommAddResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/CommAdd?SessionID=string&NetworkID=string&MailboxID=string&CommType=string&OwnerUserID=string&ECGridHosted=string&Identifier=string&URL=string&Version=string&SignData=string&EncryptData=string&CompressData=string&ReceiptType=string&HTTPAuthentication=string&HTTPUser=string&HTTPPassword=string&UseType=string&BeginUsage=string&EndUsage=string&Status=string HTTP/1.1
Host: os.ecgrid.io

```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CommIDInfo xmlns="https://os.ecgrid.io/">
  <CommID>int</CommID>
  <Type>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</Type>
  <Version>string</Version>
  <Created>dateTime</Created>
  <Modified>dateTime</Modified>
  <Hosted>boolean</Hosted>
  <Identifier>string</Identifier>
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
  <NetworkID>int</NetworkID>
  <MailboxID>int</MailboxID>
  <UseType>Undefined or Test or Production or TestAndProduction</UseType>
  <URL>string</URL>
  <MimeTypeOverride>string</MimeTypeOverride>
  <SignData>boolean</SignData>
  <EncryptData>boolean</EncryptData>
  <CompressData>boolean</CompressData>
  <BeginUsage>dateTime</BeginUsage>
  <EndUsage>dateTime</EndUsage>
  <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
  <Receipt>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</Receipt>
  <SSLClientAuthentication>boolean</SSLClientAuthentication>
  <HTTPAuthentication>
    <Type>None or Basic or Digest or Certificate</Type>
    <User>string</User>
    <Password>string</Password>
  </HTTPAuthentication>
  <Certificates>
    <Certificate>
      <CertKeyID>int</CertKeyID>
      <PartnerID>string</PartnerID>
      <PartnerURL>string</PartnerURL>
      <Type>X509 or PGP or SSH</Type>
      <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
      <KeyID>string</KeyID>
      <UserID>string</UserID>
      <SecureHashAlgorithm>string</SecureHashAlgorithm>
      <Subject>string</Subject>
      <Issuer>string</Issuer>
      <HasPrivateKey>boolean</HasPrivateKey>
      <PublicCertificate>base64Binary</PublicCertificate>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <NotBefore>dateTime</NotBefore>
      <NotAfter>dateTime</NotAfter>
      <SerialNumber>string</SerialNumber>
      <Thumbprint>string</Thumbprint>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
      <RootInfo>
        <Password>string</Password>
        <PrivatePFX>base64Binary</PrivatePFX>
      </RootInfo>
      <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
    </Certificate>
    <Certificate>
      <CertKeyID>int</CertKeyID>
      <PartnerID>string</PartnerID>
      <PartnerURL>string</PartnerURL>
      <Type>X509 or PGP or SSH</Type>
      <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
      <KeyID>string</KeyID>
      <UserID>string</UserID>
      <SecureHashAlgorithm>string</SecureHashAlgorithm>
      <Subject>string</Subject>
      <Issuer>string</Issuer>
      <HasPrivateKey>boolean</HasPrivateKey>
      <PublicCertificate>base64Binary</PublicCertificate>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <NotBefore>dateTime</NotBefore>
      <NotAfter>dateTime</NotAfter>
      <SerialNumber>string</SerialNumber>
      <Thumbprint>string</Thumbprint>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
      <RootInfo>
        <Password>string</Password>
        <PrivatePFX>base64Binary</PrivatePFX>
      </RootInfo>
      <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
    </Certificate>
  </Certificates>
</CommIDInfo>
```
***

## HTTP POST

The following is a sample HTTP POST request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
POST /v4.1/prod/ECGridOS.asmx/CommAdd HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

SessionID=string&NetworkID=string&MailboxID=string&CommType=string&OwnerUserID=string&ECGridHosted=string&Identifier=string&URL=string&Version=string&SignData=string&EncryptData=string&CompressData=string&ReceiptType=string&HTTPAuthentication=string&HTTPUser=string&HTTPPassword=string&UseType=string&BeginUsage=string&EndUsage=string&Status=string
```

```XML
HTTP/1.1 200 OK
Content-Type: text/xml; charset=utf-8
Content-Length: length

<?xml version="1.0" encoding="utf-8"?>
<CommIDInfo xmlns="https://os.ecgrid.io/">
  <CommID>int</CommID>
  <Type>none or ftp or sftp or as2 or http or oftp or x400 or gisb or rnif or cxml or undefined</Type>
  <Version>string</Version>
  <Created>dateTime</Created>
  <Modified>dateTime</Modified>
  <Hosted>boolean</Hosted>
  <Identifier>string</Identifier>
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
  <NetworkID>int</NetworkID>
  <MailboxID>int</MailboxID>
  <UseType>Undefined or Test or Production or TestAndProduction</UseType>
  <URL>string</URL>
  <MimeTypeOverride>string</MimeTypeOverride>
  <SignData>boolean</SignData>
  <EncryptData>boolean</EncryptData>
  <CompressData>boolean</CompressData>
  <BeginUsage>dateTime</BeginUsage>
  <EndUsage>dateTime</EndUsage>
  <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
  <Receipt>None or SynchronousUnsigned or SynchronousSigned or AsynchronousUnsigned or AsynchronousSigned</Receipt>
  <SSLClientAuthentication>boolean</SSLClientAuthentication>
  <HTTPAuthentication>
    <Type>None or Basic or Digest or Certificate</Type>
    <User>string</User>
    <Password>string</Password>
  </HTTPAuthentication>
  <Certificates>
    <Certificate>
      <CertKeyID>int</CertKeyID>
      <PartnerID>string</PartnerID>
      <PartnerURL>string</PartnerURL>
      <Type>X509 or PGP or SSH</Type>
      <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
      <KeyID>string</KeyID>
      <UserID>string</UserID>
      <SecureHashAlgorithm>string</SecureHashAlgorithm>
      <Subject>string</Subject>
      <Issuer>string</Issuer>
      <HasPrivateKey>boolean</HasPrivateKey>
      <PublicCertificate>base64Binary</PublicCertificate>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <NotBefore>dateTime</NotBefore>
      <NotAfter>dateTime</NotAfter>
      <SerialNumber>string</SerialNumber>
      <Thumbprint>string</Thumbprint>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
      <RootInfo>
        <Password>string</Password>
        <PrivatePFX>base64Binary</PrivatePFX>
      </RootInfo>
      <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
    </Certificate>
    <Certificate>
      <CertKeyID>int</CertKeyID>
      <PartnerID>string</PartnerID>
      <PartnerURL>string</PartnerURL>
      <Type>X509 or PGP or SSH</Type>
      <Usage>SSL or Encryption or Signature or EncryptionAndSignature</Usage>
      <KeyID>string</KeyID>
      <UserID>string</UserID>
      <SecureHashAlgorithm>string</SecureHashAlgorithm>
      <Subject>string</Subject>
      <Issuer>string</Issuer>
      <HasPrivateKey>boolean</HasPrivateKey>
      <PublicCertificate>base64Binary</PublicCertificate>
      <BeginUsage>dateTime</BeginUsage>
      <EndUsage>dateTime</EndUsage>
      <NotBefore>dateTime</NotBefore>
      <NotAfter>dateTime</NotAfter>
      <SerialNumber>string</SerialNumber>
      <Thumbprint>string</Thumbprint>
      <Status>Development or Active or Preproduction or Suspended or Terminated</Status>
      <RootInfo>
        <Password>string</Password>
        <PrivatePFX>base64Binary</PrivatePFX>
      </RootInfo>
      <CertType>cstUser or cstMachine or cstPFXFile or cstPFXBlob or cstJKSFile or cstJKSBlob or cstPEMKeyFile or cstPEMKeyBlob or cstPublicKeyFile or cstPublicKeyBlob or cstSSHPublicKeyBlob or cstP7BFile or cstP7BBlob or cstSSHPublicKeyFile or cstPPKFile or cstPPKBlob or cstXMLFile or cstXMLBlob or cstJWKFile or cstJWKBlob</CertType>
    </Certificate>
  </Certificates>
</CommIDInfo>
```

***

[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)
