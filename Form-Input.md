A `form` input is a dropdown that allows you to pick one of the forms in the given workspace.

It has the following extra settings:

- **belongsTo**: Optional. The id for the `workspace` input this should load forms from. If left blank it will default to the current workspace.

- **exclusive**: One of `true` to make it so that once picked for one input a form may not be picked for any others or `false` to let the same form be selected more than once. Defaults to `true`.


```js
config.field({
  id: 'myForm',
  name: 'Pick a form',
  help: 'This is some help text',
  required: true, // Just being explicit about it, this defaults to true anyway,
  exclusive: false,
  type: 'form'
});
```

- **filter**: Optional. A function used to filter the forms in the dropdown.

```js
const formIds = [1, 2, 3];

config.field({
  id: 'myForm',
  name: 'Pick a form',
  help: 'This is some help text',
  type: 'form',
  filter: function(form) {
	  return formIds.includes(form.id);
  }
});
```

- **orderBy**: Optional. The key used to sort the form list. The default is `order`, which is the form order in the workspace. To sort in reverse order, prefix with a `-` character.

```js
config.field({
  id: 'myForm',
  name: 'Pick a form',
  help: 'This is some help text',
  type: 'form',
  orderBy: 'name'
});
```

***

Next: [[Field Input]]