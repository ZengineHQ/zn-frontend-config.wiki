A `checkbox` input is a simple checkbox field. It is for boolean values and only supports a single check.

It does not have a required option nor does it have help

It has the following extra setting: 

- **placeholder**: Optional. Some content to display when the input is blank.

```js
config.field({
  id: 'myText',
  name: 'Do you like this?',
  type: 'radio',
  highlightedLabel: 'What is displayed when true and highlighted is set'
});
```

***

Previous: [[Text Input]] 

Next: [[Radio Input]]