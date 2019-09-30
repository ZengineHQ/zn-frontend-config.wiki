A `choice` input is a special input type that enables you to implement choices for Zengine form folders, and form
fields that implement choices; `radio`, `checkbox`, and `dropdown`.

There are three different modes:

- `select` allows only one of the configured choices to be selected
- `multi-select` allows multiple choices to be selected
- `score` allows a value to be assigned to each choice

\* Note: form folders only support `select` and `multi-select` modes

A `choice` input has the following settings:

- **belongsTo**: The field id for the `form` input this should display fields from. If left blank it will default to
the last defined form input on the current page.
- **mode**: One of `select`, `multi-select`, or `score` (see above for differences)
- **restrict**: Optional. Whether to restrict to `radio`, `checkbox`, `dropdown`, or `folder`. You can also combine
multiple types using a pipe `|` like you would when using `znData`, ie: `text-input|date-picker|radio`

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
