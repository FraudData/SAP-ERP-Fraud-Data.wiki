**BKPF-BSEG Data Set:** This data set consists of the accounting documents created while executing the legitimate and fraudulent business cases. Each case consist of multiple steps. For each accounting-relevant step, an accounting document is created. The data of accounting documents is stored into database tables BKPF (accounting document header) and BSEG (accounting document segment).  

A detailed description of the featrues can be found here:
[BKPF Features](https://www.sapdatasheet.org/abap/tabl/bkpf.html)
[BSEG Feature](https://www.sapdatasheet.org/abap/tabl/bseg.html)

**CDHDR-CDPOS Data Set:** This data sets keeps record of changes made to business data. Change documents are stored into database tables CDHDR (change document heade) and CDPOS (change document position). This data set contains detailed information on the changes (user, time stamp, affected table and attribute, value before and after change, ...) and a change indicator (U - Update, I - Insert, D - Delete).  

**Trace Data Set:** This data set consists of the SAP traces, which record authority checks within an SAP ERP system. In order to be able to execute transactions, users need the necessary permissions. A user is only able to execute a transaction if the field values of the assigned permission are consistent with the field values of the required permission. The success or failure of the execution is recorded as a return code. In addition, SAP traces contain a timestamp, the user name and the recorded permission objects, field names and field values.
