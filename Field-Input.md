A `field` input is a special dropdown that allows you to pick a field from a certain form, optionally limiting to a certain field type.

It has the following extra settings:

- **belongsTo**: Optional. The field id for the `form` input this should load fields from. If left blank it will default to the last defined form input on the current page.
- **restrict**: Whether to restrict to a certain Zengine field type. Possible options are: `text-input`, `date-picker`, `linked`, etc. You can also combine multiple types using a pipe `|` like you would when using `znData`, ie: `text-input|date-picker|radio`
- **exclusive**: One of `true` to make it so that once picked for one input a field may not be picked for any others or `false` to let the same field be selected more than once. Defaults to `true`.

```js
config.field({
  id: 'myField',
  name: 'Pick a field'
  type: 'field',
  belongsTo: 'myForm',
  restrict: 'text-input'
});
```

Note `belongsTo` is optional and can be omitted if we've already defined a `form` input in the current page:

```js
config.field({
    id: 'myForm',
    name: 'Pick a form'
    type: 'form'
  })
  .field({
    id: 'myField',
    name: 'Pick a field'
    type: 'field',
    restrict: 'text-input'
    // belongsTo automatically becomes "myForm"    <---------
});
```

***

Previous: [[Form Input]] 

Next: [[Folder Input]]