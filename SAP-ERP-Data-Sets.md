### Overview
***
All three data sets contain three target variables:
| Feature  | Description |
| ---------- | -------------- |
| Prozess | "Process" is an integer value between 1 and 32 depending on the business process or fraud variant that these tuples represent. |
| Fraud | "Fraud" takes the values 0 (no fraud) or 1 (fraud). Here, the label is set for the whole variant. |
| Fraud (2.Label) | "Fraud (2.Label)" takes the values 0 (no fraud) or 1 (fraud). Here, the label is set for the respective tuples that indicate the fraud and not for the whole variant. |  




### Accounting Data Set (BKPF-BSEG)
***
This data set consists of the accounting documents created while executing the legitimate and fraudulent business cases. Each case consist of multiple steps. For each accounting-relevant step, an accounting document is created. The data of accounting documents is stored into database tables BKPF (accounting document header) and BSEG (accounting document segment). A detailed description of the attributes is provided here: [BKPF Features](https://www.sapdatasheet.org/abap/tabl/bkpf.html), [BSEG Features](https://www.sapdatasheet.org/abap/tabl/bseg.html).

### Change Data Set (CDHDR-CDPOS)
***
This data sets keeps record of changes made to business data. Change documents are stored into database tables CDHDR (change document heade) and CDPOS (change document position). This data set contains detailed information on the changes (user, time stamp, affected table and attribute, value before and after change, ...) and a change indicator (U - Update, I - Insert, D - Delete). A detailed description of the attributes is provided here: [CDHDR Features](https://www.sapdatasheet.org/abap/tabl/cdhdr.html), [CDPOS Features](https://www.sapdatasheet.org/abap/tabl/cdpos.html).

### Trace Data Set
***
This data set consists of the SAP traces, which record authority checks within an SAP ERP system. In order to be able to execute transactions, users need the necessary permissions. A user is only able to execute a transaction if the field values of the assigned permission are consistent with the field values of the required permission. The success or failure of the execution is recorded as a return code. In addition, SAP traces contain a timestamp, the user name and the recorded permission objects, field names and field values. A detailed description of the attributes is provided here:  

| Feature  | Data Type | Description |
| -------- | --------- | ----------- |
| MANDT | cat | client |
| PROJECT  | num | project ID |
| UTO_ID | num | ID for AST_UTO table (just required for joining - can be delated) |
| VAL_ID | num | ID for AST_VAL table (just required for joining - can be delated) |
| DAT | date | date of trace |
| TIM | time | time of trace |
| RC | num | return code |
| ADDITION | cat | additional information on authority check |
| STAT_COUNT | num | counter for authority check |
| SAPUSER | cat | SAP user for whom the checked was performed |
| RFCDEST_ID | num | target system ID |
| OBJECT | cat | permission object |
| FORUSER | cat | SAP user for whom the checked was performed |
| TR_TYPE | cat | type of trace identifier |
| TR_NAME | cat | name of trace identifier |
| FIELDLINE | num | counter for permission object |
| FIELD | cat | field name of permission object |
| VALUE | cat | value of permission object |

