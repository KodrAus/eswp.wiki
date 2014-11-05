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

Below is a simple example:

```
namespace ESWP\MyTypes;

class My_Posts extends Posts {
	public function get_thumbnail($doc) {
		?>
		<div class="search-result">
			<h1><a href="<?php echo get_permalink($doc["id"]) ?>"><?php echo $doc["title"] ?></a></h1>
			<p><em>by <?php echo $doc["author"] ?><?php $this->thumbnail_get_categories($doc) ?></em></p>
			<?php if (isset($doc["excerpt"])) { echo $doc["excerpt"]; } ?>
		</div>
		<?php
	}
}
```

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

# Changing Posts Mapping

# Adding Index Analyzers and Tokenizers