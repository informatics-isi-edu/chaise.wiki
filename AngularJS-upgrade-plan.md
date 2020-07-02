AngularJS 1.7 support will end on Jun 30, 2021 (they stopped adding features to AngularJS in July 2018!) and we’re even using angular 1.6.9.  If we upgrade, it will make the process of hiring easier too (it’s almost impossible to find someone with AngularJS exp now). So this document will focus on how we can upgrade our stack and what are the alternatives that we can go with. 

_We should organize this document later. For now, we're just adding topics that we find along the way, without worrying about organizing them._

### Other dependencies
If we change our stack from AngularJS to something else, we also need to compatible alternative solutions for the dependencies that we used. The following is the list of dependencies that we should think about:

- Bootstrap UI
- Plotly
- ...

### Upgrade to Angular
We should find more information, but based on what I gathered so far, upgrading to Angular is the path of least resistance.  There is a ton of documentation on how to upgrade. The official angular document has one too: https://angular.io/guide/upgrade

Angular allows hybrid apps, so we should be able to gradually upgrade from AngularJS to angular. Based on the document that I mentioned, we can even just start preparing our apps without doing too much change. Like changing the file structure, or deploying a proper module loader. I think we should be able to streamline it and deliver features while upgrading to angular too.

We also could start by just upgrading simpler web-apps and then gradually upgrading Angular apps. 

### Switch to react
