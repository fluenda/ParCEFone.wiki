Although HP's CEF documentation is quite explicit around formatting of the messages some vendors still manage to ship non-compliant CEF messages.

Here's a list of known compatibility issues:

- FireEye - According to this [document](https://www.fireeye.com/content/dam/fireeye-www/global/en/partners/pdfs/fireeye-splunk-intro-to-integration.pdf) FireEye uses a Timezone suffix in its `rt` values, however, as described in [page 27 of the CEF document(revision 23)](https://www.protect724.hpe.com/servlet/JiveServlet/downloadBody/1072-102-9-20354/CommonEventFormatv23.pdf)

> "The time at which the event related to the activity was received. The format is MMM dd yyyy HH:mm:ss or milliseconds since epoch (Jan 1st 1970)." 

We are currently waiting for HPE to provide clarification around this and will adjust code accordingly.