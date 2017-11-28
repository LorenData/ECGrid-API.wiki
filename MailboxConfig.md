[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)

***

```C#
public partial class MailboxConfig {
        public short InBoxTimeout {get;set;}
        public byte SegTerm {get;set;}
        public byte ElmSep {get;set;}
        public byte SubElmSep {get;set;}
        public bool EBCDICFilter {get;set;}
        public bool FTPasciiFilter {get;set;}
        public bool LowPassFilter {get;set;}
        public bool MailbagPassThrough {get;set;}
        public bool DeleteOnDownload {get;set;}
        public bool StripDirectedEnvelope {get;set;}
    }
```

***
## Public Properties

* [InBoxTimeout](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#inboxtimeout) - **Short**:  The number of minutes the system should wait before sending out an e-mail notice of pending Parcels to download.
* [SegTerm](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#segterm) - **Byte**: Allows forced translation of the X12 Segment Terminator. A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
* [ElmSep](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#elmsep) - **Byte**: Allows the forced translation of the X12 Element Separator. A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
* [SubElmSep](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#subelmsep) - **Byte**: Allows the forced translation of the X12 Subelement Separator. A decimal representation of an ASCII character; the value of 0 is used to signify no translation. 
* [EBCDICFilter](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ebcdicfilter) - **Boolean**: A flag indicating if EBCDIC Filtering is enabled for this Mailbox. Contact NetOps for more information if you require this filter. 
* [FTPasciiFilter](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#ftpasciifilter) - **Boolean**: A flag indicating if FTP ASCII Filtering is enabled for this Mailbox. Contact NetOps for more information if you require this filter. 
* [LowPassFilter](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#lowpassfilter) - **Boolean**: A flag indicating if Low Pass Filtering is enabled for this Mailbox. Contact NetOps for more information if you require this filter. 
* [MailbagPassThrough](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#mailbagpassthrough) - **Boolean**: A flag indicating if ECGrid's exclusive X12.56 Mailbag Pass Through is enabled for this Mailbox. Contact NetOps for more information if you require this filter. 
* [DeleteOnDownload](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#deleteondownload) - **Boolean**: A flag indicating if the parcels are to be deleted on download is enabled for this Mailbox. 
* [StripDirectedEnvelope](https://github.com/LorenData/ECGridOS_API/wiki/Class-Properties#stripdirectedenvelope) - **Boolean**: A flag indicating if the non EDI file/parcel envelopes add are to be stripped for this Mailbox. 

***

[Back To Object Classes](https://github.com/LorenData/ECGridOS_API/wiki/Object-Classes)