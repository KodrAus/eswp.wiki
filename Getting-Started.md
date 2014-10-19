# Installation
**Supports Elasticsearch 1.3.4**

At this stage, installation is decidedly 'un-Wordpress'. The plugin isn't in the Wordpress plugins gallery and you need to use the ESWP search widget and shortcode rather than the plugin just overriding the default Wordpress search. This will change in the future. Installation requires 5 (albeit easy) steps instead of the ideal 2.
## To install:
* Clone the repository and upload the `eswp` folder to the `plugins` folder on your Wordpress server.
* Activate the plugin in Wordpress.
* Set your Elasticsearch server configuration in the options page.
* Create a new page called `search` or similar and insert just the `[eswp-search]` shortcode. This page will display your search results so you should also turn off comments or use some different page template. _This step should be deprecated in the future._
* Create another new page called `search-api` or similar and use the new `ESWP API` template for this page instead of the default. This page will handle JSON search requests.
* Replace the default Search widget on your pages with the new ESWP Search widget. _This step should be deprecated in the future._

## Out-of-the-box Posts and Comments
A vanilla installation of ESWP will let your Wordpress deployment take advantage of autocomplete, match highlighting and better results when searching through Posts and Comments. The default support for Posts and Comments is probably all you'll need unless you have other custom types, like WooCommerce products, you want indexed and searched too.
# Adding your own types
Custom types can be added in the following way:
1. Add a PHP class that overrides [BaseType](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/BaseType.php)
1. 
## For once-off projects
## For theme/plugin authors
# Overriding the default search
# Overriding the default Posts and Comments mapping
## For once-off projects
## For theme/plugin authors