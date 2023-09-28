### The Procure-to-Pay Process

***


The Procure-to-Pay process (also Purchase-to-Pay process or P2P process) is executed to supply the company with the products needed. It consists of the following activities (cf. Variant 1 BPMN diagram): create purchase requisition (PR), create purchase order (PO), release purchase order, post goods receipt (GR), enter incoming invoice (INV), and post outgoing payment (OP). The purchase requisition asserts a requirement to supply the company. This internal document contains information on the required products and their quantities. This purchase requisition can be used as a reference to create a purchase order. Depending on the company's internal release strategy, the purchase order must be released before being sent to the vendor. When a delivery arrives, the received products are verified and the goods receipt is posted. The incoming vendor invoice is entered and checked for correctness. Posting the invoice generates payables to the vendor. Finally, posting the outgoing payment transfers the invoice amount from the bank account and settles the vendor invoice. Figure 1 shows the six variants of the legitimate P2P process.  

![Appendix_P2P](https://github.com/jonasschnepf/SAP-ERP-Data-for-Fraud-Detection/assets/114564986/f5ec2a16-fc3a-482d-86d5-f81bdd7a868c)

![Appendix_P2P](https://github.com/FraudData/SAP-ERP-Fraud-Data/assets/114564986/09574ad2-67c1-4560-ac1f-ceaf7aee489b)

If no other information is given, only one product is ordered in any other variant as well. In Variant 2 the PO is created without reference to a PR, such that Step 1 is omitted. The same applies to Variant 3. In addition, the release of the PO is omitted since the value of the release limit is not exceeded. Therefore, Step 3 is not required. Variant 4 equals Variant 3. In order to distinguish Variant 4 from Variant 3, two products are ordered. In Variant 5, a PO release is not required (Step 3). Step 1 and Step 3 are omitted in Variant 6. Additionally, after entering the invoice the respective accounting document is changed (using transaction FB02) in a legitimate manner.  




### The Order-to-Cash Process  

***

Variant 1 shows an example of an O2C process for materials (selling services is not considered). The O2C process starts with a customer inquiry (INQ), which is saved in the SAP system. The subsequent customer quotation (QTN) is created with reference to the preceding inquiry. If the customer agrees, a sales order (SO) is created with reference to the preceding quotation. All following activities are initiated by creating the outbound delivery document (DLV). This includes picking the materials from storage locations and making them ready for transport. For all materials held in a warehouse, a transfer order (TO) must be created and confirmed to pick and transfer them from storage bins. The products leave the house, when the goods issue (GI) is posted. Finally, a customer billing document (BD) is created and the incoming payment (IP) is posted.  

![Appendix_O2C](https://github.com/jonasschnepf/SAP-ERP-Data-for-Fraud-Detection/assets/114564986/6c77ee68-4eaa-439b-a278-a5e35bdb7258)  

In Variant 2, the O2C process starts with the creation of the sales order. Step 1 and Step 2 are omitted. After creating the billing document an additional step is inserted into Variant 3 to display the customer line items (transaction FBL5N).

