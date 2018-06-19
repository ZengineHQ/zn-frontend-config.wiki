A `page` is nothing more than a container for fields.  It only accepts one parameter which is a unique name:

```js
var config = new multiConfigSettings('My Awesome Settings');

config.page('First Page');
config.page('Second Page');
config.page('Third Page');
```

Once you've created a page you can add fields to it by simply calling `.field()`:

```js
config.page('My Page');
config.field(fieldDefinition);

// or chain the method calls
config.page('My Page').field(fieldDefinition);
```

***

Continue and read about [[Fields]]