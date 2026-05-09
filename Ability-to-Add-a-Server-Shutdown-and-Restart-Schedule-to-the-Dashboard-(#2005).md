# Issue [#2005](https://github.com/getumbrel/umbrel/issues/2005)

## Issue Description & Requirements

As Umbrel continues to improve its usability for non-technical users, common administrative tasks should be manageable directly from the dashboard without requiring terminal access.

Before this implementation, users who wanted to automate shutdowns or restarts had to manually configure cron jobs through the command line.

The issue requested a dashboard feature that would allow users to schedule recurring shutdowns and restarts using a graphical interface.

![Dashboard picture](https://i.imgur.com/XvdmsgM.jpeg)

![Settings picture](https://i.imgur.com/rc79uSV.jpeg)

The issue can be found [here](https://github.com/getumbrel/umbrel/issues/2005).

The main goal of the solution was to provide a simple scheduling interface integrated into Umbrel's settings dashboard while hiding the complexity of cron-based scheduling from the user.

## Changes to the source code files

The fix introduced both frontend and backend modifications to support recurring shutdown and restart scheduling.

The pull request can be found [here](https://github.com/getumbrel/umbrel/pull/2134).

### Frontend changes

A new scheduling interface was added to the dashboard settings page.

This interface allows users to:

* Configure recurring schedules
* Select operation types
* Enable/disable schedules
* Edit existing schedules
* Delete schedules

![Schedule creation interface](https://i.imgur.com/JJ7Bnnv.jpeg)

![Schedule creation interface](https://i.imgur.com/iZ7k0ZK.png)

![Schedule creation interface](https://i.imgur.com/8VnMRha.png)

### Backend changes

Backend scheduling support was added to:

* Store schedules
* Execute scheduled operations
* Validate scheduling configurations
* Maintain scheduler state

![Scheduler storage logic](https://i.imgur.com/eCCcnCr.png)

![Scheduler storage logic](https://i.imgur.com/UW9aCJ7.jpeg)

![Scheduler storage logic](https://i.imgur.com/LqpxrG3.png)

Additional validation logic was also implemented to prevent malformed or conflicting schedules.

## Design of the fix

While the concept behind the feature was simple, the implementation required integrating scheduling logic with Umbrel's existing frontend and backend architecture.

The feature was designed to behave as a native dashboard setting instead of exposing raw cron syntax or terminal commands.

![Schedule Shutdown/Restart Workflow](https://i.imgur.com/s5LHEIB.jpeg)

The implemented solution allows users to:

* Create scheduled shutdowns or restarts
* Select recurring days
* Configure execution times
* Enable or disable schedules
* Remove schedules directly from the dashboard

Internally, the implementation behaves similarly to a cron-based scheduler, but the scheduling logic remains abstracted from the user.

Special care was taken to ensure:

* Existing manual shutdown/restart functionality remained unaffected
* Invalid schedules were prevented through validation
* Schedule management integrated cleanly with Umbrel's existing settings architecture
