A `folder` input is a special dropdown that allows you to pick a folder from a certain form.

It has the following extra settings:

- **belongsTo**: Optional. The field id for the `form` input this should load fields from. If left blank it will default to the last defined form input on the current page.

```js
config.field({
  id: 'myFolder',
  name: 'Pick a folder'
  type: 'folder',
  belongsTo: 'myForm'
});
```

Note `belongsTo` is optional and can be omitted if we've already defined a `form` input in the current page:

```js
config.field(formInput)
  .field({
    id: 'myFolder',
    name: 'Pick a folder'
    type: 'folder'
});
```

***

Previous: [[Field Input]] 

Next: [[View Input]]