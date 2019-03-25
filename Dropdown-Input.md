A `dropdown` input is a dropdown "select" element that allows picking items from a list.

It has the following extra setting:

- **options**: An array of option definition objects:


```js
config.field({
  id: 'myDropdown',
  name: 'Pick a choice',
  type: 'dropdown',
  options: [
    {
      value: 'off',
      label: 'Off',

    },
     {
      value: '',
      label: '--------',
      disabled: true
    }
    {
      value: 'on',
      label: 'On'
    }
  ]
});
```

***

Previous: [[Number Input]] 

Next: [[Markup Input]]