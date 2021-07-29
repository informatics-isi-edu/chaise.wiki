Rough findings and thoughts (brain dump) as we add JSON-LD to Chaise pages with the intention of showing up in results of [Google Dataset Search](https://datasetsearch.research.google.com/) and [Google Search](https://www.google.com/).

### Why do some Google Dataset search results have multiple URLs?

Sample case is [here](https://datasetsearch.research.google.com/search?query=Water%20Quality&docid=L2cvMTFxcGdsbDMwMQ%3D%3D), we can see 3 URLs for the search result. This is because Google identified them as duplicates of the same dataset, all 3 pages have JSON-LD but a part of their JSON-LD references the other 2 pages like for example the first page mentions the other pages inside the `distribution` tag of JSON-LD and that most likely helps Google identify them as duplicates. Google has of course a lot of more sophisticated techniques apart from this to cluster them.

### What is the significance of `dateModified` attribute in JSON-LD?

In many cases, the date is picked and shown as it is in the search result like [here](https://datasetsearch.research.google.com/search?query=Water%20Quality&docid=L2cvMTFxcGdsbDMwMQ%3D%3D)

<img width="1434" alt="image" src="https://user-images.githubusercontent.com/78573171/127573547-ee31c966-f9e1-4d23-9f5e-7126dc3486b6.png">

### Can we have multiple values for the JSON-LD attributes?

### 



 