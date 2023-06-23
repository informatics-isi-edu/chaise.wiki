# Accounts
- Make sure to have access to the following accounts: 
  - ISI email address. You should receive an email with your ISI account information (usually sent the same day your employment starts).
  - Slack: This is an ISI-wide service. Action will usually send an invitation to your _ISI_ email address.
  - GitHub: You can use USC/ISI/personal email to create a GitHub account. 
  - Globus ID: We're using Globus for authenticating users. Use [this link](https://app.globus.org/groups/9d596ac6-22b9-11e6-b519-22000aef184d/about) to create an account and ask to be joined to the "isrd-testers" group. Members of this group have more control over the data on our dev servers. Feel free to use any email or mode of sign up that you want.
- Once you have all the accounts, please share them with us.
  - We will invite you to our organization's GitHub, which will give proper access to our repositories.
- To access our servers, share your **public** SSH key with us. If you don't already have one, you can generate it by following [these instructions](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
  - Please make sure you're using `ed25519` for generating the SSH key. Some of our servers don't allow `rsa` keys.
  - You need to be in the ISI network to be able to ssh to our servers. So while working remotely, you have to be connected to ISI VPN. The instructions should've been provided to you by action. If that's not the case, please let us know.
- [action.isi.edu](http://action.isi.edu) (requires ISI network or VPN) contains all information about HW/SW/Network infrastructure provided at ISI.

# Meetings

We will have the Chaise standup meeting at 2:30 pm on Thursdays and Tuesdays. If we need to skip a meeting or change its time, we will communicate it with you. You can find the zoom link for this meeting in the #isrd_chaise slack channel.

In the standup meeting, you will summarize the tasks you've been working on and discuss any issues/concerns you might have. Before the meeting, you should prepare a list of questions so you can quickly review them. Also, be ready to take notes.

# Readings

Read the following papers to get a high-level understanding of the overall systems.

* Model-Adaptive User Interfaces For Collaborative Scientific Data Management. Tangmunarunkit, H.; Shafaeibejestan, A.; Chudy, J.; Czajkowski, K.; Schuler, R.; and Kesselman, C. In Copenhagen, Denmark, March 2020. [pdf](http://isrd.isi.edu/downloads/Chaise_EDBT2020.pdf)
* Model-Adaptive Interface Generation for Data-Driven Discovery. Tangmunarunkit, H.; Shafaeibejestan, A.; Chudy, J.; Czajkowski, K.; Schuler, R.; and Kesselman, C. In Sophia Antipolis, France, June 2020. [pdf](https://arxiv.org/pdf/2110.01781.pdf)
* Experiences with DERIVA: An Asset Management Platform for Accelerating eScience. Bugacov, A; Czajkowski, K; Kesselman, C; Kumar, A; Schuler, R.; and Tangmunarunkit, H. In Proceedings of the 13th IEEE International Conference on eScience, Auckland, NZ, 2017. [pdf](http://isrd.isi.edu/downloads/deriva-experiences.pdf)
* ERMrest: A web service for collaborative data management. Czajkowski, K; Kesselman, C; Schuler, R.; and Tangmunarunkit, H. In Proceedings of SSDBM 2018. [pdf](http://isrd.isi.edu/downloads/ssdbm-2018.pdf)

You can find the complete list of our publications [on the ISRD website](http://isrd.isi.edu/publications/).

# Sample Deployments
- [FaceBase](https://dev.facebase.org/chaise/recordset/#1/isa:dataset@sort(release_date::desc::,RID))
- [ATLAS-D2K](https://dev.atlas-d2k.org/chaise/recordset/#2/Protocol:Protocol@sort(RMT::desc::,RID))

# Codebases
- [Chaise](https://github.com/informatics-isi-edu/chaise) is the repository where the front-end code exists (and this wiki page).
  - record: Shows all the information for an entity.
  - recordset: Shows a set of entities that can be faceted.
  - recordedit: Gives the ability to add(or update) single or multiple entities.
  - viewer: High-resolution pyramidal, tiled image visualization tool with pan and zoom capability.

- [ERMrestJS](https://github.com/informatics-isi-edu/ermrestjs) is the repository where the web service layer exists. This communicates between Chaise and [ERMrest](https://github.com/informatics-isi-edu/ermrest) which is the database API layer.
- [ErmrestDataUtils](https://github.com/informatics-isi-edu/ErmrestDataUtils) is the repository where the data ingest code exists. This is used by the test suites in Chaise and ERMrestJS to create catalogs/schemas and to populate their associated data.
- [openseadragon-viewer](https://github.com/informatics-isi-edu/openseadragon-viewer) is a 2D image viewer that is used by the viewer app. You can find more information about the viewer app [here](https://github.com/informatics-isi-edu/chaise/blob/master/docs/viewer/viewer-app.md).
- [Deriva webapps](https://github.com/informatics-isi-edu/deriva-webapps/) are small web applications that use Chaise code but are not general to all the deployments.
  - boolean-search: Allows users to construct structured filter and navigate to the recordset app ([example](https://dev.atlas-d2k.org/deriva-webapps/boolean-search/)).
  - heatmap: Display a heatmap ([example](https://www.rebuildingakidney.org/chaise/record/#2/Common:Gene/RID=Q-3MA6))
  - plot: A general plot drawing app that can work on different tables and deployments ([example](https://www.rebuildingakidney.org/deriva-webapps/plot/?config=rbk-release-all)).
  - treeview: Display the parent-child relationship between vocabularies in a tree-like view ([example](https://dev.atlas-d2k.org/deriva-webapps/treeview/?Specimen_RID=N-GXA4)).


## Installation

In [this doc](https://github.com/informatics-isi-edu/chaise/wiki/How-to-install-Chaise-ERMrestJS-from-you-local-machine) we added easier instructions on how to install ERMrestJS, Chaise, openseadragon-viewer, and deriva-webapps. As well as how you can run test cases. 

## Developer guides

Each repository has its own self-contained developer guide:

- [Chaise react developer guide](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/dev-guide.md): Updated version of the developer guide that focuses mainly on the new ReactJS related materials. It includes React-related guidelines for code styles, installation, app structure, and common functionality. This includes general principles that we follow during development.

- [Chaise AngularJS developer guide](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/angularjs-dev-guide.md): Old developer guide that focuses on AngularJS related materials.

- [Viewer app](https://github.com/informatics-isi-edu/chaise/blob/master/docs/viewer/viewer-app.md) and [openseadargon-viewer developer guide](https://github.com/informatics-isi-edu/openseadragon-viewer/blob/master/docs/dev-docs/dev-guide.md): These documents are useful to developers that focus on viewer app. The first document explains how the viewer app works and uses openseadargon-viewer. The second document will explain the details for developers of the viewer app.

## Test guides

The following are the test guides for each repository:

- [E2E Test Guide](https://github.com/informatics-isi-edu/chaise/blob/master/docs/dev-docs/e2e-test.md): This page details how the E2E (end-to-end) test suite works including tools used, setting up the environment, and running it. This is for testing the functionality of the UI and is done automatically on GitHub Actions and SauceLabs when code is merged into the `master` branch.
- [Unit Test Guide](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/dev-docs/unit-test.md): This page details how the unit test suite works for testing ERMrestJS. Similar to the E2E test suite, this suite runs on GitHub Actions automatically when code is merged into master.

## Miscellaneous guides

- [ERMrest 101](https://github.com/informatics-isi-edu/ermrestjs/wiki/ERMrest-101): This wiki explains how we can use ERMrest from the point of view of Chaise/ERMrestJS developers.

- [Annotation document](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/annotation.md): This document goes over all the annotations that ERMrestJS/Chaise support.

- [Markdown formatting](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/markdown-formatting.md): This document focuses on the markdown integration of ERMrestJS/Chaise.

- Templating-related documents: As part of displaying values, we allow the usage of templates. [This document](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/mustache-templating.md) explains the Mustache templating while [this document](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/handlebars.md) focuses on Handlebars templating.
