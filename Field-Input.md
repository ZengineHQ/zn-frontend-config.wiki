A `field` input is a special dropdown that allows you to pick a field from a certain form, optionally limiting to a certain field type.

It has the following extra settings:

- **belongsTo**: Optional. The field id for the `form` input this should load fields from. If left blank it will default to the last defined form input on the current page.
- **restrict**: Whether to restrict to a certain Zengine field type. Possible options are: `text-input`, `date-picker`, `linked`, etc. You can also combine multiple types using a pipe `|` like you would when using `znData`, ie: `text-input|date-picker|radio`

```js
config.field({
  id: 'myField
  name: 'Pick a field'
  type: 'field',
  belongsTo: 'myForm',
  restrict: 'text-input'
});
```

 with `belongsTo` automatically set to that form.

***

Previous: [[Form Input]] 

Next: [[Folder Input]]