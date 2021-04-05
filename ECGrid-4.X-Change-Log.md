RELEASE NOTES: API UPDATES 4.X

*** v4.1 PRODUCTION ***

Chanced envelope.forward default to true
Fixed mailbag.updateStatus to update envelope objects
Modified InterchangeIDStatus to include "to" information when available
4.1.336 - 3/26/2021
*Production Deployment Complete*
Added ReportTags and ReportTag classes
Modified mailer to allow using Body string instead of Template
4.1.335 - 3/25/2021
*Production Deployment Complete*
Modified InterchangeIDStatus class
Modified api.InterchangeResend(), api._RouterResendInterchange() to return InterchangeIDStatus class
fixed envelope.routerId assignment

4.1.334 - 3/24/2021
*Production Deployment Complete*

Added InterchangeIDStatus class
Modifed error messages in envelope.validate
Modified recipient selecton in mailbag.sendErrorMessage
Modified formatting in tools.tagToTableData
_RouterResendInterchange now allows old interchanges to be canceled
Removed Logs from api.ParcelInfo() and InterchangeInfo()
changed envelope.process(), envelope.carboncopy() and api._CarbonCopyInfo for carbon copy billing
4.1.333 - 3/20/2021
*Production Deployment Complete*
Added ENVSTAT_TAASCREATED = 1006
Added ENVSTAT_TRANSLATED = 2005
Added ENVSTAT_TRANSLATED_NOTFORWARDED = 3006
Added ENVSTAT_CLOSED_CHARGE_SENDER = 4001
Added ENVSTAT_CLOSED_CHARGE_RECEIVER = 4002
Added ENVSTAT_CLOSED_CHARGE_NONE = 4003
Added MBSTAT_IN_GRID_TRANSLATE = 2006
Added MBSTAT_OUT_GRID_TRANSLATE = 4006
Added MBSTAT_OUT_GRID_TRANS_NOTFORWARDED = 6006
Changed envelope.translateIt to envelope.translateDelimiters
Added envelope.translate
envelope.updateStatus() added transLogOnly switch
added envelope.translate()
added taas class
added mailer class
added taas_apikey to web.config appSettings
added configSections.sectionGroup, mailSettings.ecgrid to web.config
