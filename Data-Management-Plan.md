Management Plan**

**Donor Information:**
Donor ID
Name
Contact Information
Date of Birth
Blood Type
Medical History

**Blood Inventory:**
Blood Bag ID
Blood Type
Quantity
Expiry Date
Donation Date
Donor ID
Storage Location

**Recipient Information:**
Recipient ID
Name
Contact Information
Blood Type
Medical History
Doctor's Prescription

**Transfusion Records:**
Transfusion ID
Donor ID
Recipient ID
Transfusion Date
Blood Bag ID
Doctor's Notes

**2. **Entity-Relationship (ER) Diagram:****
![](https://lucid.app/publicSegments/view/86de381a-bb9e-47b4-a2c0-60439290425b/image.jpeg)

Donor (1) --- (1..n) Blood Donation
Recipient (1) --- (1..n) Transfusion
Blood Bag (1) --- (1..n) Transfusion

**3. Primary Access Controls and Data Security Measures:**
Data security is vital, particularly when it comes to medicine. The following actions ought to be taken:

**Access Control:** Access control based on roles, allowing only authorized individuals to enter. Access to the system will differ for different users (e.g., administrators, nurses, and doctors).

**Encryption:** All sensitive data ought to be encrypted when it's at rest (in the database) and in transit (via HTTPS connection). By doing this, data protection is guaranteed even in the event that the actual server is compromised.

**Authentication:** To stop unwanted access to the system, utilize multi-factor authentication along with robust user authentication.

**Frequent Backups:** Make sure that the database is regularly backed up so that information can be recovered in the event of an unintentional loss or system malfunction.

**Logging and Auditing:** To keep an eye on and trace who is accessing sensitive information, put in place an extensive logging and auditing system. For accountability to be upheld, this is vital.

**4. Connecting Data Storage to Functional Needs:**

**Donor Management:** Information on donors, such as their medical background, will be kept on file in order to keep track of who has donated, when they were eligible, and how to get in touch with them.

**Blood Inventory Management:** To facilitate effective tracking of available blood units, details regarding each blood bag, such as blood type, quantity, and expiration date, will be kept on file.

**Recipient Management:** To help with blood matching and transfusion coordination, recipient data, including their medical history and prescription from a doctor, is stored.

**Transfusion Records:** This data is used to keep track of every transfusion, including the donor, recipient, and physician's notes. It is crucial for preserving an extensive medical history and guaranteeing safe transfusion practices.








