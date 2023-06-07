### Frauds in the Procure-to-Pay Process  

***

Figure 3 illustrates the selected fraud cases in the P2P process. The process steps that distinguish the fraud cases from the legitimate P2P business case are highlighted. The necessary SAP transaction codes are also added. In practice, different variants for each fraud case exist.

![Frauds_P2P](https://github.com/jonasschnepf/SAP-ERP-Data-for-Fraud-Detection/assets/114564986/34d6b803-c79b-4e28-bad5-b01c1bbec0db)  

* One-time Vendor Fraud (One-time Accounts) differs only slightly from a regular P2P process. When a purchase order is created, no vendor that exists in the vendor master is selected, but an anonymous general account. For each payment through this account, information on the vendor like address or account number must be entered manually. This can be used to make purchases from a blocked vendor or from an accomplice.  
* In case of the Vendor Flip Flop, before the outgoing payment is posted, the vendor account is changed and then changed back again. This change makes it possible to redirect a payment to another account, but by changing it back, maintain the appearance that the payment was made to the vendor's account.  
* In order to perfom a Redirected Payment to Different Payee, the option "different payee" must be activated in the master data of a vendor. When an invoice is received from this vendor, it is entered and saved in the SAP system. Afterwards the accounting document (DOC) is manipulated by manually entering a different payee. In this way, redirected payments can be admitted.  
* In the vendor master, a new vendor is created that equals a regular vendor except for the account data. This Similar Vendor (Shell Company) fraud can be disguised by placing regular purchase orders with the normal vendor and occasionally placing purchase orders and making payments to the fake vendor.  
* In case of a Kickback Fraud, the fraudster increases the purchase price for a purchase order placed with a vendor, so that the vendor receives a higher payment. Afterwards, the fraudster and vendor share the difference.  
* Personal Purchases (Larceny) for personal enrichment can be facilitated by a lack of SoD. The SAP transaction MEAN is used to create a new delivery address (e.g. a private address) within the company's central address management. After creating the purchase order, the previously created delivery address is used to overwrite the valid company address. The goods receipt is posted in the company, but the goods were actually received at the fiddled address.  


The frauds executed are based on the following business process variants:  

|            | P2P Variant 1  | P2P Variant 2 | P2P Variant 3 | P2P Variant 4 | P2P Variant 5 | P2P Variant 6 |
| ---------- | -------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| **One-time Vendor Fraud** | x | x | x | x |  |  |
| **Vendor Flip Flop**  |  | x | x |  |  |  |
| **Redirected Payment to Different Payee**  | x |  |  |  |  | x |
| **Similar Vendors (Shell Company)**  | x |  |  |  | x |  |
| **Kickback Fraud**  | x | x |  |  |  |  |
| **Personal Purchases (Larceny)**  | x | x |  | x | x |  |




### Frauds in the Order-to-Cash Process  

***

Figure 4 provides an overview of the fraud cases in the O2C process. The process steps that distinguish the fraud cases from the legitimate business cases are highlighted. In addition, the necessary SAP transaction codes are added.

![Frauds_O2C](https://github.com/jonasschnepf/SAP-ERP-Data-for-Fraud-Detection/assets/114564986/900a7ba9-7705-434e-bc5d-d364a0a06d90)

* Kickback Fraud is also found in the O2C process. However, instead of unduly increasing prices in the purchase order, kickback fraud in the O2C process involves illegitimately decreasing prices in the sales order. Likewise the fraudster may grant unjustified discounts. Fraudster and customer share the amount saved.  
* In case of Theft of Materials (Larceny), a customer orders goods, but before shipping the address is changed, and afterwards it may be changed back again, such that the goods are delivered to the wrong address.  

The frauds executed are based on the following business process variants:  

|            | O2C Variant 1  | O2C  
Variant 2 | O2C Variant 3 |
| ---------- | -------------- | ------------- | ------------- |
| **Kickback Fraud** | x | 3x (reducing sales price, granting discount for one matrial, granting discount for two materials)  |  |
| **Theft of Materials (Larceny)**  | x | x | x |
