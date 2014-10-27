The following are a series of simple use cases that can be easily implemented through the process of overriding default types, discussed [here](Getting-Started#1-add-a-php-class-that-overrides-basetype).

# Changing Post Thumbnail
See [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) for an example of a simple thumbnail. If you use the ESWP\MyTypes namespace, you only need to override the default [Posts](/KodrAus/eswp/blob/master/src/eswp/ESWP/MyTypes/Posts.php) class and extend `get_thumbnail`. Define a custom type as follows:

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

# Changing Post Mapping