A `date` input allows you to pick a date using a datepicker popup.

The possible field settings for a `date` input are as follows:

```js
config.field({
  id: 'dateFieldId',
  name: 'Name For a Date Field',
  help: 'Pick a date',
  type: 'date',
  options: {
    format: 'yy',
    mode: 'year',
    showWeeks: false
  }
})
```

The ```options``` are optional; if ```options``` is not included, the date picker will use the following defaults:

```js
options: {
  format: 'MM/dd/yyyy',
  mode: 'day',
  showWeeks: 'false'	
}
```

The default configuration displays the date as 'MM/dd/yyyy', but it saves the date as 'yyyy-MM-dd', which is the format accepted by the Zengine API.

Using the default configuration; today's date is displayed as ```04/15/2019```, while the date picker displays the days of each month, and the date will be saved as ```2019-04-15```.

If you'd prefer to __display and save__ the date in the ```MM/dd/yyyy``` format, provide ```options```
containing the desired format:

```js
options: {
	format: 'MM/dd/yyyy'
}
```

<p align="center">
  <img src="https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/date-input.png" width="300">
</p>


The options for for date formatting are:

```js
'MM/dd/yyyy' // 04/15/2019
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
