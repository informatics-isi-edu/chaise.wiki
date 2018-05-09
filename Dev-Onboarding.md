# Accounts
* Make sure to have access to the following accounts: 
  - *@isi.edu email address
  - github. You can use usc/isi/personal email to create a github account. 
  - zenhub. This is linked to the github account. 
  - slack. This is an isi-wide service. It probably needs your isi account.
  - [globusid](https://globus.org). You can use whatever email for account creation.
    - add to `isrd-testers` group
* Once you have github and globusid accounts, send them to Hongsuda to be added to the group. 
* [action.isi.edu](http://action.isi.edu) contains all information about HW/SW/Network infrastructure provided at ISI. 

# Readings
Read the following papers to get a high-level understanding of the overall systems.
* ERMrest: A web service for collaborative data management. Czajkowski, K; Kesselman, C; Schuler, R.; and Tangmunarunkit, H. In Proceedings of SSDBM 2018. [pdf](https://drive.google.com/drive/folders/1Vtq9xnScT0Eg7KytIUksP9uCDxUCoBYh)
* Experiences with DERIVA: An Asset Management Platform for Accelerating eScience. Bugacov, A; Czajkowski, K; Kesselman, C; Kumar, A; Schuler, R.; and Tangmunarunkit, H. In Proceedings of the 13th IEEE International Conference on eScience, Auckland, NZ, 2017. [pdf](http://isrd.isi.edu/downloads/deriva-experiences.pdf)
* ERMRest: An Entity-relationship Data Storage Service for Web-based, Data-oriented Collaboration. K. Czajkowski, C. Kesselman, R. Schuler, H. Tangmunarunkit. Submitted for conference 2016 [pdf](https://drive.google.com/open?id=0B078ZBI38peDU1BCajFLQWZtbTQ)
* Accelerating Data-driven Discovery with Scientific Asset ManagementR. Schuler, C. Kesselman, K. Czajkowski
In Proceedings of the 12th IEEE International Conference on eScience 2016 [pdf](https://drive.google.com/open?id=0B078ZBI38peDQ0sxNDRyTVdSMEMxNG50clZoeEphVHhjUkZv)

# Codebases
- [Chaise](https://github.com/informatics-isi-edu/chaise) is the repository where the front end code exists (and this wiki page).
- [EmrestJS](https://github.com/informatics-isi-edu/ermrestjshttps://github.com/informatics-isi-edu/ermrestjs) is the repository where the web service layer exists. This communicates between `Chaise` and [Ermrest](https://github.com/informatics-isi-edu/ermrest) which is the database API layer.

## [Dev Guide](https://github.com/informatics-isi-edu/chaise/wiki/Chaise-Dev-Guide)

Includes Angular related guidelines including when to use `$scope` vs. `controllerAs` and Error handling guidelines with promise chains and asynchronous calls. This also includes general principles that we follow during development.

## [Unit Test Guide](https://github.com/informatics-isi-edu/ermrestjs/wiki/Unit-Testing-In-ermrestjs)

This wiki page details how the unit test suite works for testing the web service layer. Similarly to the E2E test suite, this suite runs on Travis-CI automatically when code is merged into master.


## [E2E Test Guide](https://github.com/informatics-isi-edu/chaise/wiki/E2E-tests-guide)

This wiki page details how the E2E (end-to-end) test suite works including tools used, setting up the environment, and running it. This is for testing the functionality of the UI and is done automatically on Travis-CI and SauceLabs when code is merged into `master` branch.


## Annotations
* everything else: [ermrest/user-doc/annotation.md](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md)

## [Markdown Guide](https://github.com/informatics-isi-edu/ermrestjs/wiki/Template-and-Markdown-Guide)

This document explains the `Mustache` templating and how that is translated to markdown patterns that are then converted into html for the UI to display.

