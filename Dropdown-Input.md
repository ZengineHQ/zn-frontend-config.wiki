A `dropdown` input is a dropdown "select" element that allows picking items from a list.

It has the following extra setting:

- **options**: An array of option definition objects:

```js
config.field({
  id: 'myNumber',
  name: 'Pick a number',
  type: 'number',
  options: [
    {
      value: 'off',
      label: 'Off'
    },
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