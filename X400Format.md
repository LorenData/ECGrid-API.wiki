[Back To Common API Calls](https://github.com/LorenData/ECGridOS_API/wiki/Common-API-Calls)

***

Convert X.400 Address Elements into Compatible ECGrid Format.

```C#
  public string X400Format(string Country,
                           string ADMD,
                           string PRMD,
                           string Organization,
                           string OrganizationalUnit1,
                           string OrganizationalUnit2,
                           string OrganizationalUnit3,
                           string OrganizationalUnit4,
                           string Surname,
                           string GivenName,
                           string Initials,
                           string Generation,
                           string CommonName,
                           string DDA,
                           string X_121,
                           string N_ID,
                           string T_TY,
                           string T_ID)
```

***

## Parameters
  * [Country](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#country) - String
  * [ADMD](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#admd) - String
  * [PRMD](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#prmd) - String
  * [Organization](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#organization) - String
  * [OrganizationalUnit1](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#organizationalunit1) - string
  * [OrganizationalUnit2](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#organizationalunit2) - string
  * [OrganizationalUnit3](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#organizationalunit3) - string
  * [OrganizationalUnit4](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#organizationalunit4) - string
  * [Surname](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#surname) - String
  * [GivenName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#givenname) - String
  * [Initials](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#initials) - String
  * [Generation](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#generation) - String
  * [CommonName](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#commonname) - String
  * [DDA](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#dda) - String
  * [X_121](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#x_121) - String
  * [N_ID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#n_id) - String
  * [T_TY](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#t_ty) - String
  * [T_ID](https://github.com/LorenData/ECGridOS_API/wiki/Parameters#t_id) - String

***

## Returns

   string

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
            string Country = "Country";
            string ADMD = "ADMD";
            string PRMD = "PRMD";
            string Organization = "Organization";
            string OrganizationalUnit1 = "OrganizationalUnit1";
            string OrganizationalUnit2 = "OrganizationalUnit2";
            string OrganizationalUnit3 = "OrganizationalUnit3";
            string OrganizationalUnit4 = "OrganizationalUnit4";
            string Surname = "Surname";
            string GivenName = "GivenName";
            string Initials = "Initials";
            string Generation = "Generation";
            string CommonName = "CommonName";
            string DDA = "DDA";
            string X_121 = "X_121";
            string N_ID = "N_ID";
            string T_TY = "T_TY";
            string T_ID = "T_ID";

            string Results = ECGrid.X400Format(Country, ADMD, PRMD, Organization, OrganizationalUnit1, OrganizationalUnit2, OrganizationalUnit3, OrganizationalUnit4, Surname, GivenName, Initials, Generation, CommonName, DDA, X_121, N_ID, T_TY, T_ID);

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
SOAPAction: "https://os.ecgrid.io/X400Format"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <X400Format xmlns="https://os.ecgrid.io/">
      <Country>string</Country>
      <ADMD>string</ADMD>
      <PRMD>string</PRMD>
      <Organization>string</Organization>
      <OrganizationalUnit1>string</OrganizationalUnit1>
      <OrganizationalUnit2>string</OrganizationalUnit2>
      <OrganizationalUnit3>string</OrganizationalUnit3>
      <OrganizationalUnit4>string</OrganizationalUnit4>
      <Surname>string</Surname>
      <GivenName>string</GivenName>
      <Initials>string</Initials>
      <Generation>string</Generation>
      <CommonName>string</CommonName>
      <DDA>string</DDA>
      <X_121>string</X_121>
      <N_ID>string</N_ID>
      <T_TY>string</T_TY>
      <T_ID>string</T_ID>
    </X400Format>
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
    <X400FormatResponse xmlns="https://os.ecgrid.io/">
      <X400FormatResult>string</X400FormatResult>
    </X400FormatResponse>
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
    <X400Format xmlns="https://os.ecgrid.io/">
      <Country>string</Country>
      <ADMD>string</ADMD>
      <PRMD>string</PRMD>
      <Organization>string</Organization>
      <OrganizationalUnit1>string</OrganizationalUnit1>
      <OrganizationalUnit2>string</OrganizationalUnit2>
      <OrganizationalUnit3>string</OrganizationalUnit3>
      <OrganizationalUnit4>string</OrganizationalUnit4>
      <Surname>string</Surname>
      <GivenName>string</GivenName>
      <Initials>string</Initials>
      <Generation>string</Generation>
      <CommonName>string</CommonName>
      <DDA>string</DDA>
      <X_121>string</X_121>
      <N_ID>string</N_ID>
      <T_TY>string</T_TY>
      <T_ID>string</T_ID>
    </X400Format>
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
    <X400FormatResponse xmlns="https://os.ecgrid.io/">
      <X400FormatResult>string</X400FormatResult>
    </X400FormatResponse>
  </soap12:Body>
</soap12:Envelope>
```
***

## HTTP GET

The following is a sample HTTP GET request and response.  The placeholders shown need to be replaced with actual values.

```HTTP
GET /v4.1/prod/ECGridOS.asmx/X400Format?Country=string&ADMD=string&PRMD=string&Organization=string&OrganizationalUnit1=string&OrganizationalUnit2=string&OrganizationalUnit3=string&OrganizationalUnit4=string&Surname=string&GivenName=string&Initials=string&Generation=string&CommonName=string&DDA=string&X_121=string&N_ID=string&T_TY=string&T_ID=string HTTP/1.1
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
POST /v4.1/prod/ECGridOS.asmx/X400Format HTTP/1.1
Host: os.ecgrid.io
Content-Type: application/x-www-form-urlencoded
Content-Length: length

Country=string&ADMD=string&PRMD=string&Organization=string&OrganizationalUnit1=string&OrganizationalUnit2=string&OrganizationalUnit3=string&OrganizationalUnit4=string&Surname=string&GivenName=string&Initials=string&Generation=string&CommonName=string&DDA=string&X_121=string&N_ID=string&T_TY=string&T_ID=string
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
