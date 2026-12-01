# RELEASE-NOTES

This repository contains the release notes for the Schulcloud-Verbund-Software.

Workflow:
1. add a new release https://github.com/hpi-schul-cloud/RELEASE-NOTES/releases
* _images are simply dragged into the release description_
* _set the proper tag, which should be the same or similar with the release tag of the project (dof_app)_
2. After the release is rolled out, you must fetch the release for each / any instance:
* _in SHD > Allgemeine Verwaltung > Releases fetchen_

Note: The *Release Notes* are cached / stored in the database, including the images.
Each subsequent fetch will only fetch the new release notes, which are not yet stored in the database.

How this affects the user:
* **Notification Popup**: if the user has not seen the latest Release Notes yet, a popup will be shown on the next login on the dashboard page.
* **Release Notes page**: The Release Notes are available in System > Was ist neu? (/system/releases)