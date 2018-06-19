A `form` input is a dropdown that allows you to pick one of the forms in the given workspace.

It doesn't provide any additional options.

```js
config.field({
  id: 'myForm',
  name: 'Pick a form',
  help: 'This is some help text',
  required: true, // Just being explicit about it, this defaults to true anyway
  type: 'form'
});
```

***

Next: [[Field Input]]