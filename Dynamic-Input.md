A `dynamic` input is a dropdown that allows you to pick one of the fields for a given form. It will then dynamically create a second input based on the type of the field selected with all available options for the selected field if applicable.

Only the following field types are allowed:
 `radio`, `checkbox`, `dropdown`, `numeric`, `text-area`, `date-picker`, `text-input`, `state-select`, `country-select`, `year`

It has the following extra settings:

- **restrict**: Optional. Whether to restrict to a certain Zengine field type. Field types needs to be `|` seperated.

```js
config.field({
    id: 'myField',
    name: 'Pick a field',
    type: 'dynamic',
    restrict: 'text-input|radio' // doesn't allow a forms text-input or radio fields to show
});
```

<img src="https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/dynamic-number.png" width="400">

</br>

<img src="https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/dynamic-date.png" width="400">

</br>

<img src="https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/dynamic-checkbox.png" width="400">

***

Previous: [[Workspace Input]]