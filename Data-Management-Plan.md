
**Management Plan**

**Donor:**

Donor ID (Primary Key)
Donor Name
Blood Group
Medical Report
Address
Contact Number
Other Donor Information
Username
Password Hash
Email
Notifications
FAQs

**Patient:**

Patient ID (Primary Key)
Patient Name
Blood Group
Disease Information
Other Patient Information
Username
Password Hash
Email
Notifications
FAQs
Live Chat
Request History
Gift Option

**Admin:**

Admin ID (Primary Key)
Username
Password Hash
Email
Admin Homepage

**Blood Bank:**

Blood Bank ID (Primary Key)
Blood Bank Name
Address
Contact Number
Blood Bank Donors' Names
Blood Bank Notifications
FAQs
Customer Support/Chat Functionality

**Request:**

Request ID (Primary Key)
Donor ID (Foreign Key)
Patient ID (Foreign Key)
Status (Pending, Accepted, Denied)
Scheduling Information (Time, Transportation)
Gift Option


![](https://lucid.app/publicSegments/view/c23fa9c5-7df5-4ce3-9d47-dfd2bec4b57d/image.jpeg)

**Initial Data Security and Access Restriction:**

**User Authentication:** Secure user data (Donor, Patient, Admin) with username and password hashing for login. Implement password retrieval/reset procedures securely.

**Role-Based Access Control:** Implement role-based access control to ensure that only authorized users can access specific functionalities and data. For example, only an admin should have access to admin-related features.

**Encryption:** Sensitive data such as passwords and medical reports should be stored using encryption techniques. Use HTTPS to secure data transmission over the network.

**Database Security:** Ensure that the database itself is secure. Implement access controls to restrict who can interact with the database directly. Regularly update and patch the database software for security vulnerabilities.

**Data Backups:** Regularly back up data to prevent data loss due to accidents or security breaches.

**Functional Requirements to Data Storage:**

**Login:** User credentials (username and password) and roles are stored in the database for authentication.

**Profile Management:** User profiles with personal information, contact details, and other related data are stored.

**Request Management:** Request information, including donor, patient, status, scheduling, and gift option, is stored.

**Notification:** User notifications are stored and associated with their respective accounts.

**FAQ:** Frequently asked questions can be stored in a database, and user-submitted questions and answers can also be stored for future reference.

**Live Chat:** Chat messages, chat history, and user interactions in the live chat feature are stored for reference and monitoring.

**Search and View Donors:** Blood donor information is stored, and patients can search and view donor profiles.

**Accept/Deny Response:** Responses to donation requests are recorded, along with scheduling and gift options.

**Scheduling:** Information about scheduled donations, including time and transportation details, is stored.

**Gift Option:** Details of any gifts associated with donation requests are stored.

**Admin Features:** Admin login information, admin-specific data, and support/chat functionality data are stored.

**Blood Bank:** Blood bank information, including name, address, contact number, and associated donors, is stored.

**Admin the Donation Relationship:** Admins can manage the relationship between donors, patients, and blood banks through the database.

**Admin Homepage:** Data related to the admin's homepage content is stored.