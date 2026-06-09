A `field` is a form input that you add to a settings `page`.  You can add a field by calling `.field()` on a config object, provided you've added at least one page.

```js
var config = new Config('My Awesome Settings');

var fieldOptions = {
  id: 'myField',
  name: 'Test Field',
  type: 'text'
};

config.page('my page');
config.field(fieldOptions);
```
Note that fields get automatically added to the last defined page so you can chain multiple `.field()` calls after a page and add multiple fields to that page in one go:

```js
config.page('my page')
  .field(fieldOpts1)
  .field(fieldOpts2)
  .field(fieldOpts3);
```

### Options

All fields (except the special _markup_ one) have the following common options:

- **id**: A unique slug identifier. This will be used as the key in firebase to store the value
- **name**: A name. This will be used as the label
- **help**: Optional. Help text to display below the input
- **required**: One of `true` to make the input required or `false` to make it optional. Defaults to `true`.
- **type**: The `field type` (see below)
- **notCopyable**: When copyable is enabled this field is excluded from the copy. Defaults to `false`.
- **highlighted**: One of `true` or `false` to mark the input as highlighted. Highlighted inputs are displayed on the configuration list. **Note**: Only 2 fields can be highlighted at any given moment.
- **visible**: `function(config, fieldDef)`. Only show this field if the callback passed evaluates to true. 

Please note that some specific field types may also define additional options.

### Types

The following field types are available out of the box:

- [form](https://github.com/ZengineHQ/zn-frontend-config/wiki/Form-Input)
- [field](https://github.com/ZengineHQ/zn-frontend-config/wiki/Field-Input)
- [folder](https://github.com/ZengineHQ/zn-frontend-config/wiki/Folder-Input)
- [text](https://github.com/ZengineHQ/zn-frontend-config/wiki/Text-Input)
- [number](https://github.com/ZengineHQ/zn-frontend-config/wiki/Number-Input)
- [textarea](https://github.com/ZengineHQ/zn-frontend-config/wiki/Textarea-Input)
- [dropdown](https://github.com/ZengineHQ/zn-frontend-config/wiki/Dropdown-Input)
- [markup](https://github.com/ZengineHQ/zn-frontend-config/wiki/Markup-Input)
- [choice](https://github.com/ZengineHQ/zn-frontend-config/wiki/Choice-Input)
- [workspace](https://github.com/ZengineHQ/zn-frontend-config/wiki/Workspace-Input)
- [dynamic](https://github.com/ZengineHQ/zn-frontend-config/wiki/Dynamic-Input)

***

Continue on and learn about our first input type the [[Form Input]] or find out how to create [[Custom Field Types]]