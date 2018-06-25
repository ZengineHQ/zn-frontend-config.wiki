In order to support virtually any kind of configuration a plugin may need there's a way to define custom field types:

```js
var config = new Config('My Awesome Settings');

// Define a custom field type
config.fieldType({
  type: 'monkey',
  template: 'wgn-config-input-monkey'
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
<script type="text/ng-template" id="wgn-config-input-monkey">
  <!-- @TODO some magic here -->
</script>
```

Note: You have access the the same `$scope` as other fields so refer to their [implementations](https://github.com/ZengineHQ/zn-frontend-config/tree/master/src/inputs) for more details.

### Custom Options

In order to allow your field to expose custom options just add an `options` property to the definition:

```js
var fieldInput = {
  type: 'field',
  options: {
    belongsTo: {
      required: true
    },
    restrict: {
      required: false
    },
    exclusive: {
      required: false
    }
  },
  template: 'wgn-config-input-field'
};
```

Along with specifying whether the option is required you can also implement a validation callback to ensure that it's configured properly:

```js
var dropdownInput = {
  type: 'dropdown',
  options: {
    options: {
      required: true,
      validate: function (opts) {
        if (!Array.isArray(opts)) {
          return false;
        }

        var valid = true;

        angular.forEach(opts, function (o) {
          if (!angular.isObject(o)) {
            return false;
          }

          if (!('value' in o) || !('label' in o)) {
            return false;
          }
        });

        return valid;
      }
    }
  },
  template: 'wgn-config-input-dropdown'
};
```

Note: All internal Config field types are created using this API and you can see them [here](https://github.com/ZengineHQ/zn-frontend-config/blob/master/src/input.service.js) for more details.

***

Want more? Check out the [[Cookbook]] for some examples