
**Donor:**
* DonorID (unique identifier)<br>
* Name<br>
* Contact Information<br>
* Blood Type<br>
* Donation History<br>
* Health Records<br>

**Patient:**
* PatientID (unique identifier)<br>
* Name<br>
* Contact Information<br>
* Medical History<br>
* Blood Type<br>

**Admin:**
* AdminID (unique identifier)<br>
* Name<br>
* Contact Information<br>
* Role/Permissions<br>

**Blood Bank:**
* BloodBankID (unique identifier)<br>
* Name<br>
* Location<br>
* Blood Inventory<br>

**Request:**
* RequestID (unique identifier)<br>
* Requester (either Donor or Patient)<br>
* Blood Type<br>
* Requested Quantity<br>
* Date and Time<br>
* Status (e.g., pending, fulfilled)<br>

**ER Diagram:**<br>
![](https://lucid.app/publicSegments/view/780f68c1-5c00-4c9a-b53c-04524d69b21f/image.png)<br>

**Initial Data Security Measures:**<br><br>
&ensp; * Implement role-based access control to limit access to certain data. <br>
&ensp; * Donors, patients, and administrators should only access their own data, while administrators have additional privileges to run the system. <br>
&ensp; * Data access should be tracked.<br><br>
**Encryption:** <br><br>
&ensp; * Sensitive data, such as health records, medical histories, and personal information, should be encrypted both in transit and at rest. <br>
&ensp; * Use encryption technologies such as HTTPS and database encryption features.<br><br>
**Regular Backups:** <br><br>
&emsp; * Implement regular data backups to ensure data recovery in the event of data loss or system failure.<br>
&emsp; * Maintain audit logs to document who accessed the data and when, assisting with data integrity and accountability.<br><br>

**Mapping Functional Requirements to Data Storage:**<br><br>

**Donor and Patient Data:**<br><br>
&emsp; * These organizations keep track of donors' and patients' personal information as well as their medical histories. <br>
&emsp; * They meet the criterion of tracking people' health and blood type data.<br><br>
**Admin:**<br><br>
&emsp; * Admin data stores information about system administrators who manage the program. <br>
&emsp; * It is related to the functional requirement of user management and system administration.<br><br>
**Blood Bank:**<br><br>
&emsp; * The Blood Bank entity keeps track of blood inventory and its location. <br>
&emsp; * This satisfies the criterion for controlling blood supply and assuring its availability.<br><br>
**Request:** <br><br>
&ensp; * The Request entity is used to manage blood requests from patients and donors.<br>
&ensp; * It is related to the functional requirement of blood request management and tracking.<br>

