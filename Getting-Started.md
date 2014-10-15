# Installation
At this stage, installation is decidedly 'un-Wordpress'. The plugin isn't in the Wordpress plugins gallery and you need to use the ESWP search widget and shortcode rather than having the plugin just override the default Wordpress search. This will change in the future. Installation requires 5 (albeit easy) steps instead of the ideal 2.
## To install:
* Clone the repository and upload the `eswp` folder to the `plugins` folder on your Wordpress server.
* Activate the plugin in Wordpress.
* Set your Elasticsearch server configuration in the options page.
* Create a new page called `search` or similar and insert just the `[eswp-search]` shortcode. This page will display your search results so you should also turn off comments or use some different page template. _This step should be deprecated in the future._
* Create another new page called `search-api` or similar and use the new `ESWP API` template for this page instead of the default. This page will handle JSON search requests.
* Replace the default Search widget on your pages with the new ESWP Search widget. _This step should be deprecated in the future._

# Adding your own types
## For once-off projects
## For theme/plugin authors
# Overriding the default search
# Overriding the default Posts and Comments mapping
## For once-off projects
## For theme/plugin authors