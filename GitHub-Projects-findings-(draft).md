This wiki page includes all the useful information that we found regarding the GitHub Projects (beta).


**Findings:**

1. Official GitHub Documentation on using GraphQL API to update projects:
[Updating Projects using GraphQL API](https://docs.github.com/en/issues/trying-out-the-new-projects-experience/using-the-api-to-manage-projects#updating-projects)

2. Automating projects using GitHub Actions:
[Automation using GitHub actions](https://docs.github.com/en/issues/trying-out-the-new-projects-experience/automating-projects#github-actions-workflows)

3. A blog post about automating the addition of issues to projects:
[Blog](https://www.cloudwithchris.com/blog/automate-adding-gh-issues-projects-beta/)

4. Found a GitHub app for the same, but issues persist in the execution: [App](https://github.com/srggrs/assign-one-project-github-action)




**Final Resolution:**


Found the latest changelog update posted by GitHub last month for the bulk addition of issues to a project board and adding new issues to the repository through an already open issue for the same use case as us: [Changelog Post](https://github.blog/changelog/2022-04-07-the-new-github-issues-april-7th-update/)

GitHub action workflow: [Add to project action](https://github.com/actions/add-to-project)

I tried the above solution in the following test organization and repository I created: 

[Repository](https://github.com/Test-Org-Nikhil/TestRepo)


[Project Board](https://github.com/orgs/Test-Org-Nikhil/projects/1)


[Issues](https://github.com/Test-Org-Nikhil/TestRepo/issues)



**GitHub Projects Roadmap for issues:**


The issue for projects beta action workflows and archive: [https://github.com/github/roadmap/issues/280](https://github.com/github/roadmap/issues/280)

Adding new issues automatically to the project: [https://github.com/github/roadmap/issues/286](https://github.com/github/roadmap/issues/286)

Other projects beta related roadmap: [Roadmap](https://github.com/orgs/github/projects/4247/views/1?filterQuery=projects)
