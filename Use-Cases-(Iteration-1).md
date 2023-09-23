### Project: Blood Bank System

**Use Case 1: Donor Registration**

Goal: I want to sign up as a blood donor with the Blood Banking System so that I can donate blood.

Interactions: 

   * The user voluntarily submits personal data (name, contact information, age, and medical history).
   * Based on medical history, the system verifies the donor's eligibility.
   * The system makes a new donor profile if appropriate.
   * proof that your registration was successful.

_Output:_ Confirmation of successful registration.

**Use Case 2: Patient Registration**

Goal: I want to sign up as a patient with the Blood Banking System so that I can request blood.

Interactions: 

   * The user voluntarily submits personal data (name, contact information, age, and medical history).
   * Based on medical history, the system verifies the patient's eligibility.
   * The system makes a new patient profile if appropriate.
   * proof that your registration was successful.

_Output:_ Confirmation of successful registration.

**Use Case 3: User Login**

Goal: As a registered user, I want to log in to my blood bank system account to access my profile and use platform features.

Interactions:

* User provides their email and password.
* System validates the credentials.

_Output:_ Successful login, granting access to user's profile and features.

**Use Case 4: Blood Donation**

Goal: As a registered donor, my intention is to give blood via the Blood Banking System.

Interactions:

  * Blood donation is scheduled by the donor.
  * At the blood donation facility, the donor shows up.
  * The donor's blood is taken.
  * The donor's past donations are updated by the system.
  * Instructions and a thank-you message are sent to the donor after the gift.

_Output:_ Blood donation is successful.

**Use Case 5: Blood Inventory Management**

Goal: The system should keep track of and manage available blood units in order to effectively manage the blood inventory.

Interactions: 

  * Donor blood is recorded by the blood bank staff.
  * The inventory is updated by the staff with blood type and expiration dates.
  * When blood units are close to expiring, the system warns the staff.
  * Staff receives warnings from the system when inventory levels are low.
  * Blood units can be removed from inventory or marked as expired by staff.

_Output:_ Available blood units is monitored and managing is done.

**Use Case 6: Search for Blood Units**

Goal: As a doctor or requester, I wish to use the Blood Banking System to look for particular blood units.

Interaction:

  * User inputs blood type, quantity, and location.
  * The system checks the inventory for blood units that match.
  * The system displays a list of blood units that are available.
  * The user chooses the desired blood units for a request.

_Output:_ Available blood units can be found.

**Use Case 7: Blood Request**

Goal: As a doctor or other requester, I want to ask the Blood Banking System for particular blood units.

interactions: 

  * The user submits a blood request with the necessary blood units specified.
  * The system checks the request against the inventory that is currently available.
  * The system reserves the matching units for the request if it finds any.
  * confirmation of a successful blood reservation.

_Output:_ Required units of blood reservation is done.

**Use Case 8: Donor Notification**

Goal: The system should inform donors of impending donation opportunities in order to maintain a healthy donor pool.

Interactions: 

  * The system plans blood donation events or campaigns.
  * The system notifies qualified contributors about impending events.
  * Donors can confirm their attendance at the event.
  * Donors get reminders and event information.

_Output:_ The donor is informed about the blood donation.

**Use Case 9: Blood Donation History**

Goal: Access to a donor's past blood donations should be possible.

Interaction:
 
  * Logging onto their account, the donor interacts.
  * The donor views their history of contributions.
  * The software shows a list of previous donation dates and information.
  * The record of all donations a donor has made is viewable.

_Output:_ The blood donation history is accessible.

**Use Case 10: Reporting Adverse Reactions**

Goal: The objective is to enable blood donors to report any negative effects or problems they may experience after giving blood.

Interaction:

  * Logging onto their account, the donor interacts.
  * A negative reaction or problem is reported by the donor.
  * The occurrence is documented by the system and flagged for inspection.
  * The blood bank personnel can contact the donor for more information.

_Output:_ The negative effects after blood donation is noted to take necessary actions.