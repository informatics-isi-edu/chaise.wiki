# SEO findings

This document will summarize the findings of our first round of SEO experiments that we did in GUDMAP. You can find the full results, report, and plans for the next experiment [here](https://github.com/informatics-isi-edu/chaise/wiki/SEO-Experiment).

## What we learned


- We should [set up the Google search console](#google-search-console) for all deployments.


- We couldn't find any evidence of Google finding Chaise pages by crawling static sites. Therefore we need to define [sitemap](#sitemap) and list the records we want Google to crawl. After adding the sitemap, Google could properly crawl Chaise pages. It's worth mentioning that Google usually prefers the pages that load faster and will crawl those pages more frequently than others. That's why most of the crawled pages in our experiment were in the server-side rendered (SSR) list. 

- Google allocates [a limited budget](#google-crawl-budget) to each project. Therefore,
  - Don't overload your sitemap and only include the records of interest.
  - Block indexing of the pages you don't want Google to see. This can be done by [adding a `disallow` in `robots.txt`](#robotstxt), or [adding a `noindex` meta tag](https://developers.google.com/search/docs/advanced/crawling/block-indexing).


- [JSON-LD structured data](https://developers.google.com/search/docs/advanced/structured-data/intro-structured-data) helps with the discovery of static pages. It also allows us to define the page's structure and other important data related to the project. For example, you can look at the one described on the https://gudmap.org landing page.


- We didn't see any improvement in the Google search result for the records with [google-dataset](https://github.com/informatics-isi-edu/ermrestjs/blob/master/docs/user-docs/annotation.md#tag-2021-google-dataset) annotation. The annotation only affected the [Google's Dataset search](https://datasetsearch.research.google.com/), as only records with the annotation showed up in the Dataset search. Although, because of the limited crawl budget, most of the records with dataset annotation were ignored since Google preferred the server-side rendered records.


- Google marked a lot of `Gene` and `Specimen` records as duplicates. We couldn't find more information about why these pages are marked as duplicates (some of them were from different tables and had completely different page structures). 
  - We suspect using [`includeCanonicalTag` chaise-config property](https://github.com/informatics-isi-edu/chaise/blob/master/docs/user-docs/chaise-config.md#includecanonicaltag) should help. Unfortunately, GUDMAP is not using this property so we couldn't determine its effectiveness. By defining this property, Chaise will ensure to [Use a `rel="canonical"` link tag](https://developers.google.com/search/docs/advanced/crawling/consolidate-duplicate-urls#rel-canonical-link-method) for all record pages.


## Details


### Google search console

Search Console tools and reports help you measure your site's Search traffic and performance, fix issues, and make your site shine in Google Search results. Please refer to [this help page](https://support.google.com/webmasters/answer/10267942) for more information about setting up search console.

In our experiment, we mainly used the following tools in the Google search console:
  - [Index coverage report](https://support.google.com/webmasters/answer/7440203?hl=en): See which pages Google has found on your site, which pages have been indexed, and any indexing problems encountered. This is the main tool that can be used for getting information about the indexing process. Unfortunately, we couldn't find any API or automated process that would give us better/more information, so we would have to stick to this UI tool for now. The main issue with this tool is that you cannot fetch every page and details about them. Google only shows the first 1000 pages in each category, and in most cases, you cannot even see any detailed information other than whether the URL has been indexed or not.
  - [URL inspection tool](https://support.google.com/webmasters/answer/9012289): Allows us to inspect an individual URL and get information about how Google has indexed it.

### Google crawl budget

 Google allocates [a limited budget](#google-crawl-budget) to each project, and because of this, it will not crawl all the known pages of a website in one page and will separate them into multiple batches. We couldn't find any definite answer about how the budget is determined, and [their official document](https://developers.google.com/search/docs/advanced/crawling/large-site-managing-crawl-budget) mentions websites with roughly 10k pages. However, in our first experiment, GUDMAP had around 9k pages, but we observed Google is not crawling all the pages at once and doing them in smaller batches.

### robots.txt

A robots.txt file tells search engine crawlers which URLs the crawler can access on your site. You can find more information about generating this file [here](https://developers.google.com/search/docs/advanced/robots/create-robots-txt).

- Using robots.txt, you can disallow crawling on specific directories or pages.
  - We recommend defining something like [this](https://dev.facebase.org/robots.txt) on dev servers or pages that you don't Google to crawl.
  - We recommend disallowing crawling on locations that you don't want Google to look at. For example, if all the files under a hatrac location are not human-readable and you don't want them to appear in Google's results, you should disallow crawling of it. Remember that Google has a limited budget, and you should be conservative about URLs that you want Google to crawl as much as possible.
- You can list your [sitemap files](#sitemap) in this file.

### Sitemap

A sitemap tells Google which pages and files you think are important to your site and provides valuable information about these files. To help Google find pages of interest, you should create your sitemap files. You can find some information about creating a sitemap [here](https://developers.google.com/search/docs/advanced/sitemaps/build-sitemap). You can also use [this script](https://github.com/informatics-isi-edu/chaise/tree/master/sitemap) to generate sitemap files for your deployment.

- You can have as many sitemap files as you want. We recommend having multiple sitemap files containing URLs from a specific predefined category (static vs. Chaise, different schemas, etc). This will help with the Index coverage report as you can filter based on sitemap files.
- Make sure to submit your sitemap files using [Google search sitemap report](https://support.google.com/webmasters/answer/7451001) and also include it in your [robots.txt](#robotstxt).
- If your goal is to experiment and compare how different tables/categories perform in Google:
  - Don't pollute the sitemap with a lot of datasets. The more datasets, the longer it takes for google to crawl/index them.
  - Limit the number of rows and make sure they are equal if our goal is to compare different types of datasets. If we have a lot of datasets for a type, the indexing budget will most probably be spent on those and nothing else.

- After submitting your sitemap (or updating it), you should have a good idea of how Google did in about 2-3 months, and after that, it will just reindex. However, this is very subjective and depends on the number of URLs on the page.

<!--

## Suggested changes in chaise and deriva webapps

### Chaise

- The existing implementation of canonical tag uses the current host. So if it's GUDMAP, it will be GUDMAP, and if it's RBK, it will be RBK. This might not be desirable, and we might want to add support for aliases.
- In Chaise, the title of the page can have three different values:

  - `Record | <chaise-config-headTitle>` as soon as the HTML is fetched.
  - `<table-name>: pending... |  <chaise-config-headTitle>` after we fetched the catalog/schema and waiting for the data to load.
  - `<table-name>: <row-name> |  <chaise-config-headTitle>` after the data has been loaded.

  So depending on when Google has captured the page, the title displayed in the search result will be different. We might be able to improve this. Maybe only do this one time? Or find best practices?

### Deriva webapps

Deriva-webapps showed up a lot in the reports. Because Google sees each instance of deriva-webapps with different query parameters as a completely different location, this can potentially harm our search metrics because of the limited crawl/index budget. Therefore we should add canonical tags to deriva-webapps and make sure Google ignores query parameters that don't change the app's state. The canonical tag logic would most probably be different for each app:

#### Treeview
We should add the canonical tag. Treeview can be invoked with a query parameter. By adding a canonical tag, we ensure that Google should index the main treeview page and ignore the instances with a query parameter.
When the app is working in a query parameter mode, we could add a `noindex` meta tag. By doing this, we might be able to reduce the URLs that Google crawler sees and therefore increase its performance.

#### Other apps
Add the canonical tag to ignore the `pcid` and other unnecessary query params.
-->