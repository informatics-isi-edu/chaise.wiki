In the following, we've summarized how a typical Chaise app loads and how Chaise reacts to it.

1. First, the browser will fetch the assets required to show the content. In this phase, you won't see any content if you started from a fresh tab. If this is from a different page, browsers usually keep showing you the existing tab until the assets are fetched. 
  
  <img height="500" alt="step1-1" src="https://github.com/informatics-isi-edu/protein-database/assets/2129750/6da2929c-60d6-4d2f-87b8-14bde6b07b01">

2. When the first phase is done, you will see a spinner in the middle of a blank white page with "loading..." text. Chaise is fetching the session and catalog in this phase.
  
  <img height="500" alt="step-2" src="https://github.com/informatics-isi-edu/protein-database/assets/2129750/3a36819f-4111-45a7-962a-da9b3ef3edc0">


3. When the catalog and session requests are made, the navbar will appear. Chaise will now continue with fetching the schema. This is usually the slowest step.

  <img height="500" alt="step-3" src="https://github.com/informatics-isi-edu/protein-database/assets/2129750/b3b2fd11-ecbf-4eba-8ca9-326ebd773255">



4. After the schema request is made, you will see the table name and other elements on the page. Chaise is now waiting for the data to load in this phase, so we will continue showing the "loading..." spinner. We're also showing separate spinners for each facets that has to be loaded.

 <img height="500" alt="step-4" src="https://github.com/informatics-isi-edu/protein-database/assets/2129750/b168653c-0e79-40c2-a3c0-6f12ae517034">


5. When we fetched all the necessary data, all the spinners will disappear, and the page will be fully loaded.

 <img height="500" alt="step-5" src="https://github.com/informatics-isi-edu/protein-database/assets/2129750/f84c26ab-efea-4a47-9ea3-176e203c0b8f">

