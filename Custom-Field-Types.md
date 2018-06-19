In order to support virtually any kind of configuration a plugin may need there's a way to define custom field types:

```js
var config = new multiConfigSettings('My Awesome Settings');

// Define a custom field type
config.fieldType({
  type: 'monkey',
  template: 'wgn-multi-config-input-monkey'
});

// Then use it in a field inside a page.
config.page('test page')
  .field({
    type: 'monkey',
    id: 'myCustomField',
    name: 'Custom Field'
  });
```

You must then create a template to render your new field:

```html
<script type="text/ng-template" id="wgn-multi-config-input-monkey">
  <!-- @TODO some magic here -->
</script>
```

Note: You have access the the same `$scope` as other fields so refer to their [implementations](https://github.com/ZengineHQ/zn-frontend-multi-config/tree/master/src/inputs) for more details.

***

Want more? Check out the [[Cookbook]] for some examples