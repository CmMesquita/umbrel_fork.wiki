# Issue [#2041](https://github.com/getumbrel/umbrel/issues/2041)

## Issue Description & Requirements

Currently, to shut down or restart an Umbrel node, users must fully log into the dashboard, navigate to the "Settings" section, and select the "Shutdown" or "Restart" option. This process requires waiting for the system to load and authenticate, which can be highly inconvenient during urgent, time-sensitive situations or when quick access is needed. The request is to add a feature where a shutdown/restart button is accessible directly from the login screen, prompting for a password to ensure authorized access.

![alt](url)
(colocar uma imagem da login screen do umbrel)

The issue can be found [here](https://github.com/getumbrel/umbrel/issues/2041).

The solution was to introduce a lightweight power action interface directly on the login screen that interacts with new securely authenticated backend endpoints designed specifically for processing shutdown and restart commands without requiring a full dashboard session.

## Changes to the source code files

The fix introduced both frontend and backend modifications to securely support the execution of power actions from an unauthenticated view (the login screen).

The pull request can be found [here](https://github.com/CmMesquita/umbrel_fork/pull/1).

### Frontend changes

A new `PowerActionDialog` was added to the login route and integrated into the global system state.

This interface allows users to:
* Trigger a shutdown or restart directly from the login footer
* Input their password in a secure modal
* Seamlessly input their 2FA code if their account has two-factor authentication enabled
* See visual feedback and loading states while the system transitions to shutting down or restarting

<img width="auto" height="auto" alt="print1" src="https://github.com/user-attachments/assets/2a400ac8-9346-436b-ae05-f5fb2b5ef0d2" />
<img width="auto" height="auto" alt="print2" src="https://github.com/user-attachments/assets/e31488de-05d5-4cd9-bc3f-2ceae5f49cc5" />

### Backend changes

Backend validation and TRPC routing support were added to:
* Validate a user's password directly from the request input
* Validate 2FA TOTP tokens if the user has 2FA enabled
* Expose new endpoints (`shutdownWithPassword` and `restartWithPassword`) that safely execute system power commands only after credentials pass validation
* Properly manage system states (`shutting-down` and `restarting`)

<img width="auto" height="auto" alt="print3" src="https://github.com/user-attachments/assets/49a89105-b9f6-4f10-9731-2a62e5eda904" />



## Design of the fix

While the concept of adding a button was simple, the implementation required careful consideration regarding security, as exposing power actions on a public-facing login screen could leave the node vulnerable to unauthorized access. 

The feature was designed to maintain strict security protocols by mimicking the authentication flow required to log in, but instead of creating a user session, it immediately authorizes and executes the power action.

[![](https://img.plantuml.biz/plantuml/svg/TPBDRi8m48JlVeeLlS2fAgAe8eUIKgYGgWerRK-z66S3LXnlP3kawTFNCQ52_5mihVURcVNAK-kuSLMXcCsbBhdX1LZNAFIdaUAayumPhvHRa7Pll428ZUHN-edyHRWR7ZLZuUHEkkQ9YtnZgDBfZ1GPkCb6sJXxk4IIIT5qrBqOSp5YB0pC9fyM3GWbHMw_TRAjN4grXbjunm14RBBKPULWnQsjlK_4cCoWVoZXYokPFWx0RL53lq4xO00jCLp4CDTyhV2i3T2Pjim7vQYZSDlAGddPDGZdFoWgXx2YsW_Ulf0wDIgBqDVqZoPRgg6tr8ACGH7IUZ0tXapK8TPHkTVgL6RirEDgs1u_Xi_23WiwIWnfUwdVUvboxvmqrc41YUEkidxPmUP5qPehU2MUIhs16UtG6mJvrElzN_e3)](https://editor.plantuml.com/uml/TPBDRi8m48JlVeeLlS2fAgAe8eUIKgYGgWerRK-z66S3LXnlP3kawTFNCQ52_5mihVURcVNAK-kuSLMXcCsbBhdX1LZNAFIdaUAayumPhvHRa7Pll428ZUHN-edyHRWR7ZLZuUHEkkQ9YtnZgDBfZ1GPkCb6sJXxk4IIIT5qrBqOSp5YB0pC9fyM3GWbHMw_TRAjN4grXbjunm14RBBKPULWnQsjlK_4cCoWVoZXYokPFWx0RL53lq4xO00jCLp4CDTyhV2i3T2Pjim7vQYZSDlAGddPDGZdFoWgXx2YsW_Ulf0wDIgBqDVqZoPRgg6tr8ACGH7IUZ0tXapK8TPHkTVgL6RirEDgs1u_Xi_23WiwIWnfUwdVUvboxvmqrc41YUEkidxPmUP5qPehU2MUIhs16UtG6mJvrElzN_e3)

The implemented solution allows users to:
* Shut down the system quickly in emergencies without waiting for the dashboard to load
* Restart the node easily directly from the login interface
* Authenticate their identity via password and 2FA before the action takes place

Internally, the backend distinguishes between standard power actions (which require a valid session cookie) and these new login-screen actions (which validate raw credentials per request). 

Special care was taken to ensure:
* Unauthorized users cannot trigger a shutdown or restart
* 2FA (Two-Factor Authentication) rules are strictly enforced if the user enabled it
* Existing internal power logic and global UI covers (e.g., "Umbrel is shutting down..." screens) are perfectly reused to provide consistent user feedback
* Unsuccessful attempts clear gracefully, allowing the user to retry without breaking the login page state