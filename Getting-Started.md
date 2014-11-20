# Installing
**Supports ElasticSearch 1.4.0**

If you need support setting up ElasticSearch, see [this gist](https://gist.github.com/KodrAus/bdfcf689ab5d59453c82) for installing on Ubuntu. It's really not that hard.

At this stage, installation is decidedly 'un-Wordpress'. The plugin isn't in the Wordpress plugins gallery and you need to use the ESWP search widget and shortcode rather than the plugin just overriding the default Wordpress search. This will change in the future. Installation requires 6 (albeit easy) steps instead of the ideal 2.
## To install:
* Clone the repository and upload the `eswp` folder to the `plugins` folder on your Wordpress server.
* Activate the plugin in Wordpress.
* Go to Settings -> General in Wordpress and look for the ESWP section. Add the fully qualified url of your ElasticSearch server here. Putting in the url yourself means you know exactly where ESWP is going to try and find your server. Supports https, basic auth and custom paths. Some examples include:
    * `http://localhost:9200`
    * `https://user:pass@myelasticSearchserver.com:443/path/`

* Create a new page called `search` or similar and insert just the `[eswp-search]` shortcode. This page will display your search results so you should also turn off comments or use some different page template. _This step should be deprecated in the future._
* Create another new page called `search-api` or similar and use the new `ESWP API` template for this page instead of the default. This page will handle JSON search requests.
* Replace the default Search widget on your pages with the new ESWP Search widget. _This step should be deprecated in the future._

## Out-of-the-box Posts and Comments
A vanilla installation of ESWP will let your Wordpress deployment take advantage of match highlighting and better results when searching through Posts and Comments. Via the API you can also support AJAX search for autocomplete or refinements without a full page update. The default support for Posts and Comments is probably all you'll need unless you have other custom types, like WooCommerce products, you want indexed and searched too.

#Extending
See [here](Overriding-Default-Functionality) for a simple rundown of modifying default behaviour.

## Adding your own types
Custom types can be added in the following way:

### 1. Add a PHP class that overrides [BaseType](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/BaseType.php)
See the [Types](Types) page for details on what methods you can use and what they're for. Below is a simple example:

```
<?php
namespace ESWP\MyTypes;

class CustomType extends BaseType {
	public function get_order() {
		//Optional
		//Smaller values means your custom type is checked first. 
		//Good for overriding existing types, like Posts with your own logic
		//By default, if you override an existing type order will return 10
		//and if you override BaseType it will return 50

		//TODO: Set the order for identifying your custom type. 
		return 1;
	}
	
	public function wp_document_is_this_type($doc) {
		//TODO: Add your identification for Wordpress objects here
		//$doc is an object
		//This may involve checking the type of $doc, or that it has a certain property
		return false;
	}
	public function es_document_is_this_type($doc) {
		//TODO: Add your identification for ElasticSearch objects here
		//$doc is a string (the type in ElasticSearch)
		//This will involve checking that the value of $doc is equal to some value
		return false;
	}

	public function map($type) {
		//Optional
		//By default, your type will be mapped dynamically by ElasticSearch
		//at index time

		//TODO: Add your mapping logic here
		$type->setMapping(array(
			"modified" => array (
				"type" => "date"
			)
		));
	}
	
	public function index($type, $id, $doc) {
		//TODO: Add your index logic here
		$type = $index->getType(self::get_type());
		$type->addDocument(new \Elastica\Document($id, 
			array(
				"modified" => date("Y-m-d") . "T" . date("H:i:s") . ".00000"
			)
		));
	}

	public function get_search_thumbnail($doc) {
		return '
		TODO: Add your thumbnail HTML here
		';
	}

	public function get_autocomplete_thumbnail($doc) {
		return '
		TODO: Add your thumbnail HTML here
		';
	}
}
?>
```

### 2. Use a Wordpress filter to inject your type in ESWP
Use the `es_include_types` filter to inject an instance of your custom type into the [Client](/KodrAus/eswp/blob/master/src/eswp/ESWP/Client.php). 
This lets ESWP know about your new type and use it to match documents. Below is an example:

```
//Include a reference to your custom type. Here we use the CustomType defined above
include_once("CustomType.php");

//Add the filter
add_filter('es_include_types', 'add_custom_types');
function add_custom_types($types) {
	$custom_types = array(
		new CustomType()
	);
 
	// combine the two arrays
	$types = array_merge($custom_types, $types);
 
	return $types;
}
```

Note that we're passing in an _instance_ of our custom type, rather than just a _file reference_ to it.

**Important:** Don't modify the contents of the array passed in by the `es_include_types` filter other than to add an instance of each of your custom types. Otherwise you'll mess with any other potential plugins mappings and make someone very sad.

### 3. Use Wordpress hooks to index documents when changed
Use hooks provided by the theme/plugin your custom type originates from, such as when a product in an eCommerce plugin is updated, to call index and delete operations when those objects are changed in Wordpress. Below is an example that will index a post when the `post_updated` hook is called:

```
<?php
add_action("post_updated", "index_post");
function index_post($post_ID) {
	$post = get_post($post_ID);
	\ESWP\Client::index_doc($post_ID, $post);
}
?>
```

When the hook is executed, we fetch the object to be updated and call the static `index_doc` method on the [Client](/KodrAus/eswp/blob/master/src/eswp/ESWP/Client.php). An ESWP type that matches the `$post` variable (see [Types](Types) for details) will be used to index the post, using the passed in $post_ID.

### 4. Use a Wordpress filter to get all objects when reindexing
Implement the `es_get_all_docs` filter to fetch all Wordpress objects that relate to your custom types (you don't have to worry about Posts or Comments, these are supported by default). This will be called by the `index_all` method on the [Client]() when a user executes a `rebuild index` on the options page _(TODO)_. See an example below:

```
<?php
add_filter("es_get_all_docs", "get_all_posts");
function get_all_posts($docs) {
	$all = new WP_Query('showposts=10000');

	foreach ($all->posts as $doc) {
		array_push($docs, Array(
			"doc" => $doc, 
			"id" => $doc->ID)
		);
	}
	
	return $docs;
}
?>
```

Notice that the objects we add to the array passed into the filter are an array of the following form:

```
"doc" => {DOCUMENT OBJECT},
"id" => {DOCUMENT ID}
```

This allows ESWP to always know where to fetch the Id value for indexing.

That's it! It looks like a lot more effort than it actually is. See below for typical integration scenarios.

## Integration
### For once-off projects
If you aren't producing re-usable components (a more recommended path), you can add custom types to the [MyTypes directory](KodrAus/eswp/tree/master/src/eswp/ESWP/MyTypes) in the ESWP plugin itself and these will be picked up at index time.

This way, you don't need to use the `es_include_types` filter to make your type visible to the [Client](/KodrAus/eswp/blob/master/src/eswp/ESWP/Client.php).

To register hooks for indexing your custom type, create a PHP file in the [my-hooks directory](KodrAus/eswp/tree/master/src/eswp/ESWP/my-hooks) and add your hook registration in there. These will be picked up when the ESWP plugin is activated.

### For theme/plugin authors
For integrating ESWP in your theme/plugin, or to override default functionality in a more modular way, use the process described above. In short:
1. Add your custom types as PHP classes somewhere in your plugin/theme, extending [BaseType](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/BaseType.php) or implementing all its members.
2. Use the `es_include_types` filter to add your type to ESWP
3. Use hooks to call index/delete actions when your theme/plugin modifies its custom data

#Overriding
See [Overriding Default Functionality](Overriding-Default-Functionality) for details.