A `checkbox` input is a simple checkbox field. It is for boolean values and only supports a single check.

It does not have a required option nor does it have help

It has the following extra setting: 

- **highlightedLabel**: Optional. if Highlighted true, then this is what is displayed when the checkbox is checked. More like a shorter label for name.

```js
config.field({
  id: 'myText',
  name: 'Do you like this?',
  type: 'checkbox',
  highlightedLabel: 'Likes it'
});
```

***

Previous: [[Text Input]] 

Next: [[Radio Input]]