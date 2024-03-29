**Test Plan: TransefuseNow**

**Introduction**:
This test plan outlines the testing strategy for the Blood Donation System, focusing on donor and patient functionalities, administrative features, and additional optional features. The goal is to ensure the system's functionality, security, and user-friendliness.

**Purpose of the Document**:
This document serves as a guide for the testing team to validate the Blood Donation System's key functionalities and features, ensuring a reliable and secure platform.

**Summary of Goals**:
The primary goals of this test plan include:

Verifying user registration and login processes.
Validating password recovery functionality.
Testing profile management for donors and patients.
Assessing blood donation request processes.
Evaluating admin functionalities.
Testing customer support/chat, dashboard, and blood inventory management.
Ensuring database security and user-friendly interfaces.

**Constraints**:
Limited resources may affect the depth and extent of testing, prioritizing critical features for thorough examination.

**References**:
Functional Requirements Document (FReD) for ESPARTA.

**Functional Requirements**:

The   system MUST allow donor to register as users.
The system MUST allow to login for   registered Donors if credentials are valid.
The   system MUST allow users to recover their password if they have forgotten.
The system MUST allow donors to   manage their profile.
The   system MUST allow the donors to manage their blood donation requests.
The system MUST allow patient to   register as users.
The   system MUST allow to login for registered patient if credentials are valid.
The system MUST allow patient to   recover their password if they have forgotten.
The   system MUST allow patient to request the blood with the blood type they   provide.
The system MUST allow patients to   manage their profile.
The   system MUST allow users to manage their blood donation requests.
The system MUST authorize admins   if credentials are valid.
The   system MUST allow admin to administrate the user profiles.
The system MUST enable admin to   administrate the donation relationship.
The   system MUST provide admin side customer support/chat functionality.
The system MUST provide admin   dashboard functionality.
The   system MUST allow admin to manage blood inventory.
The system MUST provide an   assistance platform like live chat to contribute immediate assistance to the   users.
The   system MUST make FAQs to the users.
The system MUST maintain database   of registered users securely.
The   system SHOULD allow users to request by blood type.
The system SHOULD offer a   user-friendly interface for registering and updating user information.
The   system MAY allow users to share their donation status on social media   platforms.
The system MAY include a blood   donation scheduler that recommends optimal donation intervals.
The   system MAY implement a blood donation loyalty program for donors.

**Features to be Tested**:

**Donor Functionality**:

Verify donor registration.
Test donor login with valid credentials.
Validate password recovery for donors.
Assess donor profile management.
Test blood donation request creation and management.

**Patient Functionality**:

Verify patient registration.
Test patient login with valid credentials.
Validate password recovery for patients.
Test blood request creation based on blood type.
Assess patient profile management.

**Admin Functionality**:

Verify admin login with valid credentials.
Assess admin user profile administration.
Test donation relationship administration.
Validate admin-side customer support/chat.
Test admin dashboard functionality.
Assess blood inventory management.

**Features not to be Tested**:
**Blood Donation Scheduler**:

The scheduler functionality will not be tested in this phase.
Blood Donation Loyalty Program:

The loyalty program will not be tested in this phase.
1. Offline Mode (Excluded due to resource constraints)

**Approach**:
Required Tools:

Testing framework (e.g., Selenium for UI testing, JUnit for unit testing).
Load testing tools (e.g., Apache JMeter).
Security testing tools (e.g., OWASP ZAP).

**Methods:**

**Functional Testing**:

Validate user registration and login processes.
Test profile management for donors and patients.
Assess blood donation request processes.
Evaluate admin functionalities.

**Security Testing**:

Validate the security of the database and user authentication.
Conduct penetration testing using tools like OWASP ZAP.
Test Deliverables:

**For each functional requirement**:

**Donor Functionality**:

**How it will be tested**: Automated and manual functional testing.

**Test Cases**:

General Case: Successful donor registration and login.
Error Case: Testing system response to invalid login credentials.
Edge Case: Testing profile management with various input scenarios.
Pass/Fail Criteria:

General Case: Donor functionality should work without errors.
Error Case: The system should handle invalid credentials gracefully.
Edge Case: Profile management should handle various scenarios without data corruption.
Patient Functionality:

How it will be tested: Automated and manual functional testing.

Test Cases:

General Case: Successful patient registration and login.
Error Case: Testing system response to invalid login credentials.
Edge Case: Testing blood request creation with various blood types.
Pass/Fail Criteria:

General Case: Patient functionality should work without errors.
Error Case: The system should handle invalid credentials gracefully.
Edge Case: Blood request creation should work for various blood types.
Admin Functionality:

How it will be tested: Automated and manual functional testing.

Test Cases:

General Case: Successful admin login and dashboard functionality.
Error Case: Testing system response to invalid login credentials.
Edge Case: Testing blood inventory management.
Pass/Fail Criteria:

General Case: Admin functionality should work without errors.
Error Case: The system should handle invalid credentials gracefully.
Edge Case: Blood inventory management should work without data discrepancies.


---

| Test Case ID | Test Case Description           | Created By | Reviewed By | Version | 
|--------------|--------------------------------|------------|-------------|---------|
| 1            | Test the Login Functionality  | Sandhya     | Aparna     | 2.1     |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Scenarios
*Prerequisites:*
1. Access to Chrome Browser

*Test Data:*
1. Userid = ajay
2. Pass = 123
3. 
4. 

#### Test Scenario:
Verify on entering valid userid and password, the customer can login

| Step # | Step Details            | Expected Results        | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|-------------------------|-------------------------|----------------|----------------------------------------|
| 1      | Navigate to localhost:3000 | Site should open     | As Expected    | Pass                                   |
| 2      | Enter Userid & Password    | Credential can be entered | As Expected    | Pass                                   |
| 3      | Click Submit               | Customer is logged in  | As Expected    | Pass                                   |
| 4      |                           |                         |                |                                        |


---

| Test Case ID | Test Case Description           | Created By | Reviewed By | Version |
|--------------|--------------------------------|------------|-------------|---------|
| 2            | Test the Register Functionality | Aparna   | Sandhya     |         |

### QA Tester’s Log

| Tester's Name | Date Tested | Test Case (Pass/Fail/Not Executed) |
|---------------|-------------|--------------------------------------|
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |
|               |             |                                      |

### Test Conditions

*Prerequisites:*
1. 
2. 
3. 
4. 

#### Test Scenario:

*Prerequisites:*

| S # | Prerequisites:             | Test Data Requirement |
|-----|----------------------------|-----------------------|
| 1   |                            |                       |
| 2   |                            |                       |
| 3   |                            |                       |
| 4   |                            |                       |

| Step # | Step Details           | Expected Results       | Actual Results | Pass / Fail / Not executed / Suspended |
|--------|------------------------|------------------------|----------------|----------------------------------------|
| 1      | Click on Sign up       | Form should open       |                |                                        |
| 2      | Enter the user name    | Take the input         |                |                                        |
| 3      | Click on Sign up       | Alert saved success    |                |                                        |

---                              |