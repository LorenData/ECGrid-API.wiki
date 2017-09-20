[Back To ECGridOS User's Guide Home](https://github.com/LorenData/ECGridOS_API/wiki/ECGridOS-User's-Guide)

***

Traditionally, EDI has been transported over Value Added Networks (VANs). To accommodate trading partners on different VANs, interconnects were created to route traffic between the different networks.

First generation VANs built private mailbox networks, provided basic value added services and delivered numerous system integration services. The big players were the usual big IT companies such as IBM and GEIS.

With the advent of the Internet, second generation (2G) VANs emerged that routed data over the internet, and began providing a greater variety of web-based services and less traditional system integration. In order to be competitive, these 2G VANs required the same interconnects as the traditional VANs had.

ECGrid was born out of this need, allowing 2G VANs to rapidly build their differentiating value added services, while outsourcing their interconnect needs.

ECGridOS brings ECGrid to full third generation (3G) level, allowing it to operate as a fully programmable, interconnect routing infrastructure switch between 1G and 2G VANs.

## Mailbagging

Once Interconnects were created between 1G VANs, it quickly became evident that there was a need to track interchanges that went over the Interconnects. The ANSI ASC X12 standards body developed a protocol known as the X12.56 Mailbag Protocol.

Mailbagging created a structure and mechanism by which VANs can track delivery and communicate structural problems with interchanges automatically over the Interconnects.

ECGrid is 100% X12.56 compatible and implements this protocol with any Network which will comply with the standard.

ECGrid has also developed a powerful extension of this protocol which allows X12.56 information to pass through from one ECGrid Network connection to another. Please contact ECGrid NetOps if you are interested in implementing this feature.

## ECGrid Connected Networks

As of the publication of this document, ECGrid provides full interconnect capability to the following 1G and 2G Value Added Networks.

Those listed in plain text maintain traditional 1G interconnects with ECGrid. Those listed in italics are maintaining 2G or 3G connectivity with ECGrid. Those in bold are using the X12.56 Mailbag Protocol.

NetworkID|Name
---------|----
**201**|**Advanced Communications Systems**
250|BCE Emergis (Bell Canada)
243|Commport Communications
_430_|_CovalentWorks Corporation_
106|Department of VA - Financial Services
**257**|**Descartes (GLN)**
256|DINET UK
**228**|**Easylink (AT&T)**
**253**|**EC/EDI, Inc. (Promethean Software)**
**231**|**EDS**
_302_|_Energy Services Group_
246|Fountainhead Communications
212|GXS - Global eXchange Services
**215**|**GXS (IBM Advantis)**
_600_|_GXS (IBM DEBX)_
**255**|**I-Connect**
**214**|**Inovis (Peregrine/Harbinger)**
239|Internet Commerce Corporation
305|Internet Operations Center/Netlink
247|InterTrade Systems Corp.
**233**|**Kleinschmidt**
**235**|**Nubridges (MCI/Worldcom)**
**224**|**Softshare**
_602_|_Sole Technology, Inc._
_401_|_SPS Commerce - CERTLD_
_409_|_SPS Commerce - SPSCLD2_
_403_|_SPS Commerce - SPSLDCAT_
_406_|_SPS Commerce - SPSLDHRTH_
_402_|_SPS Commerce - SPSLDHUB_
_411_|_SPS Commerce - SPSLDNGI_
_301|_SPS Commerce - SPSLDSAC__
_407_|_SPS Commerce - SPSLDVAN_
_405_|_SPS Commerce - SPSLDVND_
**237**|**Sterling Commerce**
225|Technology Management Programs
251|Transentric
_440_|_Trubiquity (Trinary Systems)_
258|True Commerce, Inc.
104|U.S. DoD DAASC Hub (DTDN)
101|U.S. Federal GEX Ogden
241|Vantree Systems Inc.
_490_|_Winrep Software_
**249**|**York Worldwide - Foundation**

***

[Back To ECGridOS User's Guide Home](https://github.com/LorenData/ECGridOS_API/wiki/ECGridOS-User's-Guide)
