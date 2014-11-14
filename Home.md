See [Getting Started](https://github.com/KodrAus/eswp/wiki/Getting-Started) for a quick rundown on how to start using ESWP in your projects.
# Project Goals
## Why another Wordpress ElasticSearch plugin?
ESWP started life as an internal tool because I found Wordpress's default search not well suited to serious projects, and the existing plugins for ElasticSearch tried to hide too much of the underlying data and query design, making extending them to get the most out of ElasticSearch for the specific needs of the projects clunky.
## What's the point?
The goal of ESWP is to provide an extensible framework for Wordpress developers who are familiar with ElasticSearch to integrate the solution that's right for their theme/deployment with as little fuss as possible. The connection to Elasticsearch is handled by [Elastica](https://github.com/ruflin/Elastica), an Elasticsearch PHP client.
ESWP is intentionally light on admin UI. Custom types and extending the default search is best done in code, so you get as much access to the ElasticSearch cluster as you need so you can to do what you want. It's expected that you have a working understanding of PHP and ElasticSearch to get the most out of implementing search your way.

# Features
* Entity style design. Define your types as classes and encapsulate all functionality related to them in the one place
* Total control over mapping, indexing and searching for your own custom types. See [Types](https://github.com/KodrAus/eswp/wiki/Types) for more details
* Overridable default implementations for Wordpress Posts and Comments including autocomplete, match highlighting and aggregations
* Extensible JSON API available to Wordpress for supporting AJAX search features in your projects