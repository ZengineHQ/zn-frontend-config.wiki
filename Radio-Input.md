A `radio` input is a radio field. Each checkbox is defined in the options as described below.


```js
config.field({
			id: 'colorChoice',
			name: 'Favorite Color',
			help: '',
			options: [
				{
					label: 'Red',
					value: 'red'
				},
				{
					label: 'Green',
					value: 'green'
				},
				{
					label: 'Blue',
					value: 'blue'
				}
			],
			type: 'radio',
			required: true

		});
```

***

Previous: [[Checkbox Input]] 

Next: [[Textarea Input]]