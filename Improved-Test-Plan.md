**Improved Test Plan**
**Introduction:**

This test plan outlines the testing strategy for the Blood Bank System, focusing on donor and patient functionalities, administrative features, security, and user-friendliness. The goal is to ensure the system's functionality, security, and reliability in managing blood donations effectively.

**Purpose of the Document:**

This document serves as a guide for the testing team to validate the Blood Bank System's key functionalities and features, ensuring a reliable and secure platform for managing blood donations.

**Summary of Goals:**

**The primary goals of this test plan include:**

* Verifying user registration and login processes.
* Validating password recovery functionality.
* Testing profile management for donors and patients.
* Assessing blood donation request processes.
* Evaluating admin functionalities.
* Testing customer support/chat, dashboard, and blood inventory management.
* Ensuring database security and user-friendly interfaces.

**Constraints:**

Limited resources may affect the depth and extent of testing, prioritizing critical features for thorough examination.

**References:**

Functional Requirements Document (FRD) for the Blood Bank System (functional requirements).

**Functional Requirements:**

**Donor Functionality:**

* The system MUST allow donors to register as users.
* The system MUST allow registered donors to login.
* The system MUST enable donors to recover their password.
* The system MUST allow donors to manage their profiles.
T* he system MUST enable donors to manage their blood donation requests.

**Patient Functionality:**

* The system MUST allow patients to register as users.
* The system MUST allow registered patients to login.
* The system MUST enable patients to recover their password.* 
* The system MUST allow patients to request blood with specific blood types.
* The system MUST allow patients to manage their profiles.
* The system MUST enable patients to manage their blood donation requests.

**Admin Functionality:**

* The system MUST authorize admins with valid credentials.
* The system MUST allow admins to administrate user profiles.
* The system MUST enable admins to administrate donation relationships.
* The system MUST provide admin dashboard functionality.
* The system MUST allow admins to manage blood inventory.

**Optional Features:**

* The system SHOULD provide an assistance platform like live chat.
* The system SHOULD offer FAQs to users.
* The system MAY allow users to request blood by blood type.
* The system MAY include a blood donation scheduler.
* The system MAY implement a blood donation loyalty program.

**Features to be Tested:**

**User Registration and Login:**

* Verify successful user registration with valid credentials.
* Verify successful user login with valid credentials.
* Test registration and login with maximum allowed length of username and password.
* Test registration and login with alphanumeric characters, special characters, and spaces.
* Attempt registration with an existing username and verify error message.
* Attempt login with invalid username/password and verify error message.

**Password Reset:**

* Verify successful password reset with valid username.
* Verify receipt of reset code via email for password reset.
* Test password reset with special characters in username.
* Test password reset with an expired reset code.
* Attempt password reset with invalid username and verify error message.
* Attempt password reset with incorrect reset code and verify error message.

**Profile Management:**

* Verify successful update of donor and patient profile information.
* Verify updated profile information is displayed correctly.
* Test profile updates with maximum allowed length of fields.
* Test profile updates with special characters and spaces.
* Attempt to update profile with invalid data and verify error message.
* Attempt to access profile page without authentication and verify access is denied.

**Blood Donation Request:**

* Verify successful blood donation request submission by patients.
* Test blood donation requests with various blood types.
* Verify successful management of blood donation requests by users.
* Test unsuccessful blood donation request submission.
* Test blood donation request management with different user roles.

**Admin Functionality:**

* Verify successful admin login with valid credentials.
* Test admin authorization with different permission levels.
* Verify successful administration of user profiles by admins.
* Test administration of donation relationships.
* * Verify functionality of admin dashboard.
* Assess blood inventory management by admins.

**Optional Features:**

* Test functionality of assistance platform like live chat.
* Verify accessibility and usefulness of FAQs.
* Test blood request by blood type functionality.
* Assess blood donation scheduler functionality.
* Evaluate blood donation loyalty program features.

**Features not to be Tested:**

* Blood Donation Scheduler
* Blood Donation Loyalty Program
* Offline Mode (Excluded due to resource constraints)

**Approach:**

**Required Tools:**

* Testing framework (e.g., Selenium for UI testing, JUnit for unit testing).
* Load testing tools (e.g., Apache JMeter).
* Security testing tools (e.g., OWASP ZAP).

**Methods:**

* User Interface (UI) Testing
* Integration Testing
* User Acceptance Testing (UAT)

**Test Deliverables:**

* Detailed test cases and test scripts for each functionality.
* Test reports including pass/fail criteria, issues encountered, and their resolutions.
* This improved test plan provides a comprehensive strategy for testing the Blood Bank System, covering critical functionalities to ensure its reliability, security, and user-friendliness.