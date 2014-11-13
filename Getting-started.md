** Note: this repo is currently in development. Please help us test and report any issues you encounter.**

# Getting started

1. View the demo services here: http://qld-gov-au.github.io/qgov-mam-angularjs/demo/
2. Copy one of the demo services: https://github.com/qld-gov-au/qgov-mam-angularjs/tree/master/app/demo
3. all configuration is done through the HTML templates

## dataset

- You must host your data on [data.qld.gov.au](https://data.qld.gov.au)
- The dataset must be in a format supported by CKAN and have the data API enabled (CSV format recommended)
- Each row represents a single result to display on the map
- Your dataset must include these 3 columns:
  1. _Title_ (may be named _Name_) must be unique for each row of data. Used in URLs.
  2. _Longitude_
  3. _Latitude_
- Column headings may include spaces, but the templates will look a little more cryptic.

If lat and lng are blank, the result is assumed to be statewide.

## Templates

### index.html

This is the main page for your service, with additional code to load the angularjs framework.
We used 1.2.26 for increased IE support.

- you must provide a link to a dataset hosted on [data.qld.gov.au](https://data.qld.gov.au). Example:
  ```html
  <meta name="DCTERMS.source" scheme="DCTERMS.URI" content="https://data.qld.gov.au/dataset/test-csc/resource/81d78d4f-0cad-4145-9fe6-43526036cabf" />
  ```
- you should edit the page title, metadata, breadcrumbs and navigation like you would on any page (we are considering dynamically controlling titles and navigation based on the current page being viewed in the app—thoughts?)

### General templating

- The detail view requires a `vm.item` prefix on each column name.
- The search view is using a `result` prefix, but this can be changed by [editing this line](https://github.com/qld-gov-au/qgov-mam-angularjs/blob/master/app/demo/transport/search.html#L74) `result in vm.searchResults`
- for a column named 'Services' use `{{ vm.item.Services }}`
- columns with spaces require this syntax—example: for 'Additional information' use `{{ vm.item[ 'Additional information' ] }}
- to hide markup if a column is blank, use [ngif](https://code.angularjs.org/1.2.26/docs/api/ng/directive/ngIf) [See example](https://github.com/qld-gov-au/qgov-mam-angularjs/blob/master/app/demo/transport/search.html#L79)
- for more information, read [angular templates](https://code.angularjs.org/1.2.26/docs/guide/templates)


### search.html

Includes the search results template. Edit to match the data in your dataset.
Will show 10 items per page.

### detail.html

Shows information for a single item.

### error.html

Shown when there is an error pulling data from CKAN.