A `number` input is a simple numeric field. 

It has the following extra setting:

- **placeholder**: Optional. Some content to display when the input is blank.
- **min**: Optional. The minimum value to accept for this input.
- **max**: Optional. The maximum value to accept for this input.

```js
config.field({
  id: 'myNumber',
  name: 'Pick a number',
  type: 'number',
  placeholder: 'Insert number here...',
  min: 0,
  max: 10
});
```

***

Previous: [[Password Input]] 

Next: [[Dropdown Input]]