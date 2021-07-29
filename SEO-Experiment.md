Rough findings and thoughts (brain dump) as we add JSON-LD to Chaise pages with the intention of showing up in results of [Google Dataset Search](https://datasetsearch.research.google.com/) and [Google Search](https://www.google.com/).

### Why do some Google Dataset search results have multiple URLs?

Sample case is [here](https://datasetsearch.research.google.com/search?query=Water%20Quality&docid=L2cvMTFxcGdsbDMwMQ%3D%3D), we can see 3 URLs for the search result. This is because Google identified them as duplicates of the same dataset, all 3 pages have JSON-LD but a part of their JSON-LD references the other 2 pages like for example the first page mentions the other pages inside the `distribution` tag of JSON-LD and that most likely helps Google identify them as duplicates.

 