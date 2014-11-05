The following are a series of simple use cases that can be easily implemented with your own simple ESWP types.

[How to define a custom ESWP type](Getting-Started#1-add-a-php-class-that-overrides-basetype)

[What methods are available on an ESWP type?](Types)

# Overriding the default search
_TODO_

# Overriding Posts and Comments mapping
You can override the default types in ESWP by following the same process for [adding custom types](#adding-your-own-types) above, but extend [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) or [Comments](KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Comments.php) instead of the base type.

See the [Elasticsearch Docs](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/mapping.html) for a definition of what mapping is.

See the [Elastica PHP Docs](http://elastica.io/getting-started/storing-and-indexing-documents.html#section-mapping) to find out how you can use Elastica's syntax to map your custom types.

If you use the ESWP\MyTypes namespace, you only need to override the default [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) class and extend `map`.

Below is a simple example:

```
namespace ESWP\MyTypes;

class My_Posts extends Posts {
    public function map($type) {
        $type->setMapping(array(
                "modified" => array (
                    "type" => "date"
                ),
                "content" => array (
                    "type" => "string"
                ),
                //TODO: Add your mapping logic here, or delete the comma above
        ));
    }
}
```
**Important:** Elasticsearch doesn't let you change the type of a field after it's been mapped, so if you want to make significant changes to existing documents you'll have to delete the type in Elasticsearch and reindex.

# Changing Posts Thumbnail
See [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) for an example of a simple thumbnail. 

If you use the ESWP\MyTypes namespace, you only need to override the default [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) class and extend `get_thumbnail`. Define a custom type as follows:

```
namespace ESWP\MyTypes;

class My_Posts extends Posts {
    public function get_thumbnail($doc) {
        ?>
        <!-- TODO: Add your HTML rendering here --!>
        <?php
    }
}
```
That's it!

# Adding Index Analyzers and Tokenizers
You can add your own index [Analyzers](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/analysis.html#analysis), [Tokenizers](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/analysis-tokenizers.html#analysis-tokenizers) and [Filters](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html#analysis-tokenfilters) using the following Wordpress Filters:

* Analyzers: `es_get_index_analysers`
* Tokenizers: `es_get_index_tokenisers`
* Filters: `es_get_index_filters`

Add your analyzers, tokenizers and filters in the following format:

###Analyzers
```
add_filter("es_get_index_analysers", "get_analysers);
function get_analysers($analysers) {
	$my_analysers = array(
		"index_analyzer" => array(
            "type" => "custom",
            "tokenizer" => "my_standard",
            "filter" => array("lowercase", "my_snowball")
        ),
        "search_analyzer" => array(
            "type" => "custom",
            "tokenizer" => "my_standard",
            "filter" => array("standard", "lowercase", "my_snowball")
        )
	);
	
	return array_merge($analysers, $my_analysers);
}
```

###Tokenizers
```
add_filter("es_get_index_tokenisers", "get_tokenisers);
function get_tokenisers($tokenisers) {
	$my_tokenisers = array(
		"my_standard" => array(
            "type" => "standard",
            "max_token_length" => "1000"
        )
	);
	
	return array_merge($tokenisers, $my_tokenisers);
}
```

###Filters
```
add_filter("es_get_index_filters", "get_filters);
function get_filters($filters) {
	$my_filters = array(
		"my_snowball" => array(
            "type" => "snowball",
            "language" => "German"
        )
	);
	
	return array_merge($filters, $my_filters);
}
```