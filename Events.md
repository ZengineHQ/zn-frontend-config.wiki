Events are emitted at various stages of the Config workflow and can be used to achieve deeper customization for more complex settings forms.

In order to listen for an event you register a handler using `.on()`:

```js
config.on('init', function (data) {
  console.log('config was initialized with', data);
});
```

A few special events allow you to modify config data.  See the [[Cookbook]] for more examples.

```js
// Alter configuration data just before it's saved into Firebase.
config.on('save', function (data) {
  data.foo = 'bar';
  return data;

  // You can return a promise too.
  return $q.when(data);
});
```

You can chain multiple `on()` calls to subscribe to any number of events and also attach multiple listeners to the same event.

The following events exist:

- `init` when all firebase data has been loaded and the plugin has initialized, receives the data fetched from Firebase
- `add` when a new configuration is created, receives the barebones configuration object that will be used. This is useful if you need to perform some first-time setup for new configurations
- `save` before configuration is saved, receives the config as a param. This is useful if you need to perform some last minute changes or even if you need to create a webhook and add its `id` and `secret key` to the config
- `edit` when a configuration is selected for editing, receives the config as a param
- `discard` when changes are being discarded for the config being edited, receives no params. This is useful if you need to perform additional cleanup or perform any extra action such as going to a default tab
- `delete` when a configuration is deleted, receives the config as a param. This is useful to do some additional cleanup such as delete a webhook
- `enable` when a configuration is enabled, useful to enable a webhook
- `disable` when a configuration is disabled, useful to disable a webhook

***

Find out how to create [[Custom Field Types]]