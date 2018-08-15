A `form` input is a dropdown that allows you to pick one of the forms in the given workspace.

It has the following extra settings:

- **exclusive**: One of `true` to make it so that once picked for one input a form may not be picked for any others or `false` to let the same form be selected more than once. Defaults to `true`.
- **belongsTo**: Optional. The id for the `workspace` input this should load forms from. If left blank it will default to the current workspace.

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

***

Next: [[Field Input]]