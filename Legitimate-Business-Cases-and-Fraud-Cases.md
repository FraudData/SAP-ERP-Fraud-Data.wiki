### The Procure-to-Pay Process

The Procure-to-Pay process (also Purchase-to-Pay process or P2P process) is executed to supply the company with the products needed. It consists of the following activities (cf. Variant 1, BPMN diagram in Figure 1): create purchase requisition (PR), create purchase order (PO), release purchase order, post goods receipt (GR), enter incoming invoice (INV), and post outgoing payment (OP).  
The purchase requisition asserts a requirement to supply the company. This internal document contains information on the required products and their quantities. This purchase requisition can be used as a reference to create a purchase order. Depending on the company's internal release strategy, the purchase order must be released before being sent to the vendor. When a delivery arrives, the received products are verified and the goods receipt is posted. The incoming vendor invoice is entered and checked for correctness. Posting the invoice generates payables to the vendor. Finally, posting the outgoing payment transfers the invoice amount from the bank account and settles the vendor invoice.  
Figure 1 shows the six variants of the legitimate P2P process.  

![Appendix_P2P](https://github.com/jonasschnepf/SAP-ERP-Data-for-Fraud-Detection/assets/114564986/f5ec2a16-fc3a-482d-86d5-f81bdd7a868c)

**Fig. 1: P2P process variants**

If no other information is given, only one product is ordered in any other variant as well. In Variant 2 the PO is created without reference to a PR, such that Step 1 is omitted. The same applies to Variant 3. In addition, the release of the PO is omitted since the value of the release limit is not exceeded. Therefore, Step 3 is not required. Variant 4 equals Variant 3. In order to distinguish Variant 4 from Variant 3, two products are ordered. In Variant 5, a PO release is not required (Step 3). Step 1 and Step 3 are omitted in Variant 6. Additionally, after entering the invoice the respective accounting document is changed (using transaction FB02) in a legitimate manner.  



### The Order-to-Cash Process
