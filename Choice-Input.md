A `choice` input is a special input that allows you to deal with Zengine fields that have choices, ie: `radio`, `checkbox` and `dropdown` fields.

There are three different modes: `select`, `multi-select`, `score`.

- _Select_ allows one of the field's choices to be selected, for example: what the correct answer is
- _Multi Select_ allows one or more of the field's choices to be selected.
- _Score_ allows a value to be assigned to each of the field's choices

It has the following extra settings:

- **belongsTo**: The field id for the `form` input this should display fields from. If left blank it will default to the last defined form input on the current page.
- **mode**: One of `select`, `multi-select`, or `score` (see above for differences)
- **restrict**: Optional. Whether to restrict to `radio`, `checkbox` or `dropdown`. You can also combine multiple types using a pipe `|` like you would when using `znData`, ie: `text-input|date-picker|radio`

```js
config.field({
  id: 'myChoice',
  name: 'Pick the correct answer',
  type: 'choice',
  mode: 'select',
  restrict: 'radio'
});
```

## Examples

Here's a Choice input in "select" mode:

![Choice select mode](https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/choice-select.png)

Here's a Choice input in "score" mode:

![Choice score mode](https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/choice-score.png)

***

Previous: [[Markup Input]] 

Next: [[Workspace Input]]