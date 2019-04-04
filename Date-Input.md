A `date` input allows you to pick a date using a datepicker popup.

The possible field settings for a `date` input are as follows;

```js
config.field({
  id: 'dateFieldId',
  name: 'Date',
  help: 'Pick a date.',
  type: 'date',
  options: {
    date: new Date(),
    format: 'yy',
    mode: 'year',
    showWeeks: false
  }
})
```

The ```options``` are optional; if ```options``` is not included, the date picker will use the following defaults;

```js
options: {
  date: new Date(),
  format: 'M/d/yyyy',
  mode: 'day',
  showWeeks: 'true'	
}
```

Which will result in today's date formatted as ```4/3/2019```, and the date picker displaying all of the days of the month, as well as the week numbers.

<p align="center">
  <img src="https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/date-input.png" width="300">
</p>

The ```date``` option can be configured with any date, as long as it is an instance of the ```Date``` object.

```js
// valid
options: {
  date: new Date('March 31, 2019')
}

// invalid
options: {
  date: 'March 31, 2019'
}
```

There are three acceptable ```format``` options;

```js
'M/d/yyyy' // 4/3/2019
'yyyy' // 2019
'yy' // 19
```

The ```mode``` option specifies what the date picker should display;

```js
'day' // displays the days of each month
'month' // displays the months of each year
'year' // displays only years
```

The ```showWeeks``` option determines if the date picker
will display the number of each week, if ```mode``` is set to 'day'.

```js
'true' // displays week numbers
'false' // does not display week numbers
```
