# What is a type?
In ESWP, a type is a PHP class that forms an Elasticsearch type from some PHP object. For a good example of what these types can look like, see [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php).

# Methods on an ESWP type
## *_document_is_this_type()
There are two variations of this method:

* `wp_document_is_this_type`
* `es_document_is_this_type`

The former checks against objects that are going to be indexed, for example Wordpress posts. The latter checks string values taken from the `_type` field in ElasticSearch. Both return a boolean:

```
public function wp_document_is_this_type($doc) {
	return get_class($doc) === "WP_Post";
}
public function es_document_is_this_type($doc) {
	return $doc === "posts";
}
```

## map()
Used to map the type in Elasticsearch. Normally Elasticsearch will be able to figure this out for you on the fly, but if you have non-standard analyzers or nested types then you'll need to add that mapping before indexing. This can be handled in the `map` method on your type.

## index()
Used to index a document in Elasicsearch. This is where you build an array representing your type in Elasticsearch from a Wordpress object and have it shipped off to your index.

## query()
Use your own search query for your type, rather than the standard implementation provided on [BaseType](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/BaseType.php). You have full control over the Elasticsearch Query DSL.

## get_*_thumbnail()
As with the `document_is_this_type` set of methods, there are a couple of variations of `get_thumbnail` for defining the markup for different circumstances:

* `get_search_thumbnail` for a full thumbnail on the results page
* `get_autocomplete_thumbnail` for a partial thumbnail in an autocomplete box

The names `search` and `autocomplete` in the method name align with the possible values of `query_type` in the [Client](/KodrAus/eswp/blob/master/src/eswp/ESWP/Client.php) `search_docs` method.

## get_order()
**Optional:** Used to order the list of all types known to ESWP when determining the class to use to index a Wordpress object.

Smaller values means a type is checked sooner. This is good if you have classes that override others and need them to be matched first. It's also good if you have a particular type that is the match for the majority of your indexed objects and you want to save time by having it checked first. Below is an example:

```
public function get_order() {
	return 10;
}
```

## get_type()
**Optional:** Defaults to the class name converted to lowercase, unless the base type is another ESWP type, in which case it uses that class name instead. Take the following examples:

```
//Returns 'posts'
class Posts extends BaseType {
}
```
```
//Returns 'my_posts'
class My_Posts extends BaseType {
}
```
```
//Returns 'posts'
class My_Posts extends Posts {
}
```
```
//Returns 'posts'
class My_Posts {
    public function get_type() {
        return "posts";
    }
}
```