## General Usage

`.id()` is a method that, when provided a unique set of characters, enables multiple instances of the ```Config``` module to coexist.

```js
var firstConfig = new Config('My Settings');

firstConfig.id('My Identifier');

var secondConfig = new Config('My Second Settings');

secondConfig.id('My Second Identifier');
```

Internally, all non-letter and non-number characters are stripped, and the remaining characters are
formatted in Camel Case.

```js
// externally
var firstConfig = new Config('My Settings');

// internally
id === 'mySettings'; // true

// externally
var firstConfig = new Config('My_Settings-Appendage.123');

// internally

id === 'mySettingsAppendage123'; // true
```

Conceptually, the provided id becomes a layer in firebase, which insulates each instance's details.
So, obtaining your settings from firebase is a matter of including the Camel Case formatted string as part of the path in your firebase queries.

Assuming you're utilizing the
[zn-backend-firebase](https://github.com/ZengineHQ/zn-backend-firebase) module;

```js
var firebase = require('@zenginehq/backend-firebase');

firebase.load([
	{{workspaceId}},
	{{settingsId}},
	'settings',
	{{configId}}
]);
```

```id()``` also integrates with
[zn-frontend-webhooks](https://github.com/ZengineHQ/zn-frontend-webhooks); the provided identifier, formatted in Camel Case, will be included in the webhook(s)' query.

Again, assuming you're utilizing the
[zn-backend-firebase](https://github.com/ZengineHQ/zn-backend-firebase) module;

```js
var firebase = require('@zenginehq/backend-firebase');

var myConfigId = req.query.configId;
var mySettingsId = req.query.id;
var myWorkspaceId = req.params.workspaceId;

firebase.load([
	myWorkspaceId,
	mySettingsId,
	'settings',
	myConfigId
]);
```

## Things to Keep in Mind

* The ```Config``` module does not validate the uniqueness of the provided characters; it is the
developer's responsibility to ensure that the provided string will result in a unique identifier.
	* If multiple instances are provided the same string, there is potential to overwrite
	and/or pollute the particular settings to which that identifier belongs.
	* Assuming two instance have the same configuration details (forms, fields, etc.), if they are
	provided the same string, duplicate instances can be observed.
* The ```Config``` module does not validate the presence of any special characters
	* If provided the string ```'Config Id $500.00'```, the module will not complain about the 
	```$``` or ```.``` symbols, but they will be removed internally, resulting in ``configId500``.
